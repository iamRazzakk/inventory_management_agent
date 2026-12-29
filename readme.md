# Inventory Product Search with LangChain, Gemini, and Qdrant

A small Express API that answers questions about a product catalog using retrieval augmented generation, usually shortened to RAG.

Products are embedded with Google Gemini and stored as vectors in Qdrant. When a question comes in, the server finds the most similar products, passes them to Gemini as context, and returns an answer built only from those retrieved products. Product records are also kept in MongoDB.

To be clear about the name: this is a read-only semantic product search service. It does not update stock, take orders, or manage suppliers, and there is no autonomous agent or LangGraph in the code.

## How it works

1. A client sends a question to `POST /search/ai`.
2. The question is embedded and Qdrant returns the 5 most similar products from the collection.
3. If nothing matches, the API replies that no relevant products were found.
4. Otherwise the matched products are placed into a strict prompt that tells Gemini to answer only from that context, as a bullet list with product name, price, and category.
5. If the context does not contain the answer, the model is instructed to say it does not have that information in the product catalog.
6. The model reply is returned as JSON.

## System design

### Architecture

```mermaid
flowchart TD
    Client[Client / Frontend] -->|POST /search/ai| API[Express API Server]

    subgraph Backend[Backend]
        API --> SearchRoute[POST /search/ai]
        SearchRoute --> Embedding[Google Gemini Embedding Model]
        SearchRoute --> QdrantSearch[Qdrant Similarity Search]
        QdrantSearch --> Context[Build Product Context]
        Context --> GeminiChat[Google Gemini Chat Model]
        GeminiChat --> Response[AI Response JSON]
    end

    subgraph DataLayer[Data Layer]
        Products[fake_products.json] --> Chunk[chunkArray.js]
        Chunk --> Seed[Seeding Function]
        Seed --> Mongo[(MongoDB products)]
        Seed --> Qdrant[(Qdrant Vector DB)]
    end

    QdrantSearch --> Qdrant
    API --> Mongo
    Response --> Client
```

### Main Components

- **Express Server**: Handles API routes and JSON request/response.
- **MongoDB**: Stores product records in the `store_agent.products` collection.
- **Qdrant**: Stores product embeddings for semantic search.
- **LangChain**: Connects the embedding model, Qdrant vector store, and chat model.
- **Google Gemini Embedding**: Converts product text and user questions into vectors.
- **Google Gemini Chat**: Generates the final answer from retrieved product context.
- **Seeding Function**: Reads `fake_products.json`, splits products into batches of 50, inserts each batch into MongoDB, and sends the same batch to Qdrant after converting each record into a document format.

### Request Flow

1. Client sends a product-related question.
2. API receives the question through `POST /search/ai`.
3. Qdrant performs similarity search using embeddings.
4. Top 5 matching products are retrieved.
5. Product details are formatted as context.
6. Gemini generates an answer using only that context.
7. API returns the answer as JSON.

## Tech stack

- Node.js with ES modules and Express 5
- LangChain for the model and vector store integration
- Google Gemini `gemini-2.5-flash` for chat answers
- Google Gemini `gemini-embedding-001` for embeddings
- Qdrant as the vector database
- MongoDB for product records
- dotenv for environment variables
- nodemon for running the server in development

## Product data

Each product record has this shape:

```json
{
  "product_id": 1,
  "name": "Example product",
  "category": "electronics",
  "price": 99.99,
  "stock": 25
}
```

The repo includes two sample datasets. `fake_products.json` is the file the seeding code reads. `fake_products_100k.json` is a much larger dataset that no code currently uses.

## Setup

You need three things running or reachable before search will work:

- A MongoDB database. The code connects to a database named `store_agent` and a collection named `products`.
- A Qdrant instance with a collection already created. The default collection name is `store_agent`.
- A Google API key for Gemini chat and embeddings.

Install dependencies:

```bash
npm install
```

Create a `.env` file in the project root:

```env
PORT=4000
IP_ADDRESS=127.0.0.1
MONGODB_URI=your_mongodb_connection_string
QDRANT_URL=http://localhost:6333
QDRANT_COLLECTION_NAME=store_agent
GOOGLE_API_KEY=your_google_api_key
```

Notes on the variables:

- `PORT` defaults to 4000 if it is not set.
- `IP_ADDRESS` is only used in the startup log line.
- `QDRANT_COLLECTION_NAME` defaults to `store_agent`.
- `GOOGLE_API_KEY` is required by the LangChain Google classes, even though the code never names it directly.
- Never commit your real `.env` file. It is listed in `.gitignore`.

Start the server:

```bash
npm run dev
```

## Seeding the catalog

Seeding is disabled by default. The `createProductIntoDB()` function in `index.js` reads `fake_products.json`, inserts the products into MongoDB in batches of 50, and adds them to Qdrant as embedded documents, but its call inside `app.listen` is commented out. So the MongoDB data and the Qdrant collection must already exist before search returns useful answers.

If you enable seeding to load the sample data, turn it off again afterwards. As written, it inserts fresh copies on every run, with no upsert or cleanup, so leaving it on duplicates the catalog on each restart.

## API

### GET /

Health check. Returns:

```json
{
  "message": "Server is running successfully."
}
```

### POST /search/ai

Request body:

```json
{
  "input": "Show me wireless headphones under 100 dollars"
}
```

Example with curl:

```bash
curl -X POST http://localhost:4000/search/ai \
  -H "Content-Type: application/json" \
  -d '{"input": "Show me wireless headphones under 100 dollars"}'
```

Example response:

```json
{
  "ai": "- Product name: Wireless Headphones\n- Price: 79.99\n- Category: electronics"
}
```

Responses:

- `200` with an `ai` field containing the answer, or a message that no relevant products were found.
- `400` with an error message when `input` is missing.
- `500` with an error message when MongoDB, Qdrant, or the model call fails.

## Project structure

- `index.js` is the whole backend. It sets up Express, connects to MongoDB, defines the seeding function, and exposes the two routes.
- `chunkArray.js` is a small helper that splits an array into fixed-size chunks for batched inserts.
- `fake_products.json` is the sample catalog used by the seeding code.
- `fake_products_100k.json` is a larger sample dataset, currently unused.

## Notes

- This is a learning and demo project for RAG product search, not a production inventory system.
- There is no authentication, rate limiting, or CORS setup, so do not expose it publicly as it is.
- Search quality depends on the products already embedded in Qdrant. An empty collection means empty answers.
- There are no tests yet, and the only npm script is `dev`.
