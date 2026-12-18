# MCP Qdrant Server - Tool Reference

This document provides comprehensive documentation for all MCP Qdrant Server tools, designed for external AI systems to programmatically interact with the server.

## Server Connection

- **HTTP Endpoint**: `http://localhost:8080/mcp`
- **Protocol**: JSON-RPC 2.0
- **Content-Type**: `application/json`

### Request Format
```json
{
  "jsonrpc": "2.0",
  "method": "<tool_name>",
  "params": { <parameters> },
  "id": 1
}
```

### Response Format
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": { <response_data> }
}
```

---

## Tool Reference

### 1. hybridSearch

Perform hybrid vector search across Qdrant collections with result aggregation.

**Parameters:**
- `queryText` (string, required): The search query text
- `limit` (integer, optional): Maximum number of results to return (default: 5)
- `summarize` (boolean, optional): Whether to summarize results using LLM (default: false)

**Example Request:**
```json
{
  "jsonrpc": "2.0",
  "method": "hybridSearch",
  "params": {
    "queryText": "vector database architecture",
    "limit": 10,
    "summarize": true
  },
  "id": 1
}
```

**Example Response:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "success": true,
    "results": [
      {
        "collection": "qdrant-doc",
        "score": 0.857,
        "payload": "...",
        "metadata": {
          "url": "/documentation/overview/",
          "text": "Qdrant is a vector database..."
        }
      }
    ],
    "summary": "Qdrant is a high-performance vector database...",
    "collectionsSearched": 3,
    "failedCollections": [],
    "errorMessage": "",
    "fallbackUsed": false
  }
}
```

**Model & dimension handling:** Each collection is searched with the embedding model
declared for it (see `setCollectionModel`); collections whose model is unknown fall back
to the configured default model. If a collection's vector dimension does not match the
query vector (e.g. a snapshot imported with a different embedding model), that collection
is skipped and reported in `failedCollections` with an explanatory `errorMessage`, while
the remaining collections are still searched.

---

### 2. listCollections

List all Qdrant collections with metadata including point counts, dimensions, and embedding models.

**Parameters:** None

**Example Request:**
```json
{
  "jsonrpc": "2.0",
  "method": "listCollections",
  "id": 1
}
```

**Example Response:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "success": true,
    "collections": [
      {
        "name": "vpms",
        "pointsCount": 67223,
        "vectorDimension": 768,
        "distanceMetric": "Cosine",
        "status": "Green",
        "cacheSize": 1048576,
        "totalDocuments": 31172,
        "embeddingModel": "all-minilm:l6-v2",
        "embeddingModelSource": "registry"
      }
    ]
  }
}
```

**Model reporting:** `embeddingModel` is the model this collection's data was embedded
with, resolved in this order: static configuration (`mcp.embedding.collection-models`)
→ registry declaration (`setCollectionModel`) → `embedding_model` field in the points'
payload. When none of the three knows, `embeddingModel` is empty and
`embeddingModelSource` is `"unknown"` — the server never silently reports the global
default model. The internal registry collection (`mcp-collection-registry`) is not
listed and not searched.

---

### 3. getCollectionInfo

Get detailed information about a specific Qdrant collection.

**Parameters:**
- `collectionName` (string, required): Name of the collection

**Example Request:**
```json
{
  "jsonrpc": "2.0",
  "method": "getCollectionInfo",
  "params": {
    "collectionName": "vpms"
  },
  "id": 1
}
```

**Example Response:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "success": true,
    "info": {
      "name": "vpms",
      "pointsCount": 67223,
      "vectorDimension": 768,
      "distanceMetric": "Cosine",
      "status": "Green",
      "embeddingModel": "all-minilm:l6-v2",
      "embeddingModelSource": "registry"
    },
    "errorMessage": ""
  }
}
```

---

### 4. createCollection

Create a new Qdrant collection with specified vector configuration.

**Parameters:**
- `collectionName` (string, required): Name of the new collection
- `dimension` (integer, required): Vector dimension (e.g., 768, 384)
- `distance` (string, required): Distance metric ("Cosine", "Euclidean", "Dot", "Manhattan")
- `embeddingModel` (string, optional): Embedding model this collection's data uses;
  recorded in the registry so later ingests and searches resolve the right model even
  before the first point exists. Omit to fall back to the globally configured default.

**Example Request:**
```json
{
  "jsonrpc": "2.0",
  "method": "createCollection",
  "params": {
    "collectionName": "my_collection",
    "dimension": 768,
    "distance": "Cosine",
    "embeddingModel": "nomic-embed-text-v2-moe"
  },
  "id": 1
}
```

**Example Response:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "success": true,
    "collectionName": "my_collection",
    "errorMessage": ""
  }
}
```

---

### 5. deleteCollection

Delete a Qdrant collection and all its data. The collection's registry entry (its
embedding-model declaration) is removed as well. The internal registry collection
`mcp-collection-registry` cannot be deleted.

**Parameters:**
- `collectionName` (string, required): Name of the collection to delete

**Example Request:**
```json
{
  "jsonrpc": "2.0",
  "method": "deleteCollection",
  "params": {
    "collectionName": "my_collection"
  },
  "id": 1
}
```

**Example Response:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "success": true,
    "message": "Collection deleted successfully"
  }
}
```

---

### 6. backupCollection

Create a snapshot backup of a Qdrant collection.

**Parameters:**
- `collectionName` (string, required): Name of the collection to backup
- `backupPath` (string, optional): Path for the backup file (default: collection-specific)

**Example Request:**
```json
{
  "jsonrpc": "2.0",
  "method": "backupCollection",
  "params": {
    "collectionName": "vpms",
    "backupPath": "./backups/vpms-snapshot"
  },
  "id": 1
}
```

**Example Response:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "success": true,
    "message": "Backup created at ./backups/vpms-snapshot"
  }
}
```

---

### 7. restoreCollection

Restore a Qdrant collection from a snapshot backup.

**Parameters:**
- `collectionName` (string, required): Name for the restored collection
- `snapshotPath` (string, required): Path to the snapshot file
- `overwriteExisting` (boolean, optional): Whether to overwrite if collection exists (default: false)

**Example Request:**
```json
{
  "jsonrpc": "2.0",
  "method": "restoreCollection",
  "params": {
    "collectionName": "vpms-restored",
    "snapshotPath": "./backups/vpms-snapshot",
    "overwriteExisting": false
  },
  "id": 1
}
```

**Example Response:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "success": true,
    "message": "Collection restored successfully"
  }
}
```

---

### 8. listDocuments

List documents in a collection with pagination support.

**Parameters:**
- `collectionName` (string, optional): Name of the collection (default: searches all)
- `limit` (integer, optional): Maximum documents to return (default: 100)
- `offset` (integer, optional): Number of documents to skip (default: 0)

**Example Request:**
```json
{
  "jsonrpc": "2.0",
  "method": "listDocuments",
  "params": {
    "collectionName": "vpms",
    "limit": 10,
    "offset": 0
  },
  "id": 1
}
```

**Example Response:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "success": true,
    "totalDocuments": 31172,
    "documents": [
      {
        "collection": "vpms",
        "documentId": "doc_001",
        "chunkCount": 12
      }
    ]
  }
}
```

---

### 9. getDocumentInfo

Get detailed information about a specific document.

**Parameters:**
- `documentId` (string, required): Unique identifier of the document
- `collectionName` (string, optional): Collection name (searches all if not specified)

**Example Request:**
```json
{
  "jsonrpc": "2.0",
  "method": "getDocumentInfo",
  "params": {
    "documentId": "doc_001",
    "collectionName": "vpms"
  },
  "id": 1
}
```

**Example Response:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "success": true,
    "document": {
      "documentId": "doc_001",
      "collection": "vpms",
      "chunkCount": 12,
      "metadata": {
        "title": "Document Title",
        "url": "https://example.com/doc"
      }
    }
  }
}
```

---

### 10. ingestDocument

Ingest a document into Qdrant with automatic text chunking and embedding.

**Parameters:**
- `documentId` (string, required): Unique identifier for the document
- `content` (string, required): Document content to ingest
- `collectionName` (string, optional): Single target collection; used when `targetCollections` is not given. Without any target, the server falls back to the configured mode (`all` = every existing collection, otherwise the configured list)
- `targetCollections` (array of strings, optional): Collections to add document to (takes precedence over `collectionName`)
- `chunkSize` (integer, optional): Size of text chunks in characters (default: 1000)
- `chunkOverlap` (integer, optional): Overlap between chunks in characters (default: 200)

**Example Request:**
```json
{
  "jsonrpc": "2.0",
  "method": "ingestDocument",
  "params": {
    "documentId": "doc_001",
    "content": "This is the document content...",
    "targetCollections": ["vpms", "vpmshelp"],
    "chunkSize": 1000,
    "chunkOverlap": 200
  },
  "id": 1
}
```

**Example Response:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "success": true,
    "chunksIndexed": 12,
    "indexedCollections": ["vpms", "vpmshelp"],
    "failedCollections": [],
    "errorMessage": ""
  }
}
```

**Model & dimension handling:** Each target collection is embedded with the model
declared for it (registry/payload/config, falling back to the configured default).
Before writing, the produced vector dimension is validated against the collection's
configured dimension: a mismatch (e.g. a collection restored from a snapshot with a
different embedding model) fails that collection cleanly with an explanatory
`errorMessage` and lists it under `failedCollections`, instead of writing incompatible
vectors or crashing with an opaque Qdrant error. If a declared model is not available
on the embedding service, the ingest fails with the service's error message.

---

### 11. deleteDocument

Delete a document from one or all collections.

**Parameters:**
- `documentId` (string, required): Unique identifier of the document to delete
- `collectionName` (string, optional): Specific collection to delete from (deletes from all if not specified)

**Example Request:**
```json
{
  "jsonrpc": "2.0",
  "method": "deleteDocument",
  "params": {
    "documentId": "doc_001",
    "collectionName": "vpms"
  },
  "id": 1
}
```

**Example Response:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "success": true,
    "message": "Document deleted successfully",
    "collectionsDeleted": ["vpms"]
  }
}
```

---

### 12. rebuildDocumentCache

Rebuild the document cache for improved performance on a specific collection.

**Parameters:**
- `collectionName` (string, optional): Name of the collection (rebuilds all if not specified)

**Example Request:**
```json
{
  "jsonrpc": "2.0",
  "method": "rebuildDocumentCache",
  "params": {
    "collectionName": "vpms"
  },
  "id": 1
}
```

**Example Response:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "success": true,
    "message": "Document cache rebuilt successfully",
    "collection": "vpms"
  }
}
```

---

### 13. setCollectionModel

Declare which embedding model a collection's data was embedded with. Use this after
importing a snapshot (or otherwise loading externally embedded data) so ingests and
searches use the right model instead of the global default. The declaration is stored
in the internal registry collection and survives independently of the collection's
points; ingested documents additionally record the model in each point's payload.

**Parameters:**
- `collectionName` (string, required): Name of an existing collection
- `embeddingModel` (string, required): Embedding model name (as served by the embedding service, e.g. `nomic-embed-text-v2-moe`)

**Example Request:**
```json
{
  "jsonrpc": "2.0",
  "method": "setCollectionModel",
  "params": {
    "collectionName": "vpms",
    "embeddingModel": "nomic-embed-text-v2-moe"
  },
  "id": 1
}
```

**Example Response:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "success": true,
    "collectionName": "vpms",
    "errorMessage": ""
  }
}
```

---

## Error Handling

All responses include a `success` boolean field. On failure:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "success": false,
    "errorMessage": "Error description here"
  }
}
```

Common error scenarios:
- Collection not found
- Invalid parameters
- Connection issues with Qdrant
- Embedding service unavailable
- Dimension mismatch between the embedding model and a collection's vector size
  (reported per collection with an explanation, e.g. after importing a snapshot
  with a different embedding model)

---

## Configuration Notes

### Default Collections
The server is configured with default collections (e.g., `vpms`, `vpmshelp`). If no collection is specified in parameters, operations may apply to all configured collections.

### Embedding Models
Different collections may use different embedding models. Vector dimensions for each collection are read directly from Qdrant.

The embedding model used for a collection is resolved in this order:
1. **Static configuration**: `mcp.embedding.collection-models.<collection>.model`
2. **Registry**: a declaration recorded via `setCollectionModel` or the `embeddingModel`
   parameter of `createCollection`, stored in the internal `mcp-collection-registry`
   collection (never listed or searched)
3. **Point payload**: the `embedding_model` field written into every ingested chunk
   (travels with snapshot backups/restores)

If none of the three knows the model, the global default model is used for operations,
but the produced vector dimension is validated against the collection before writing or
searching; a mismatch fails cleanly with an explanatory error instead of corrupting the
collection. `listCollections`/`getCollectionInfo` report the resolved model and its
source (`config` / `registry` / `payload` / `unknown`) and never silently report the
global default for collections whose model is unknown.

### Summarization
When `summarize: true` is set in `hybridSearch`, results are summarized using the configured LLM (default: `gemma4` via Ollama). If no LLM is configured, the server falls back to simple concatenation of results.

---

## Usage Best Practices

1. **Search**: Always use `hybridSearch` for querying; it automatically searches across relevant collections
2. **Pagination**: Use `limit` and `offset` in `listDocuments` for large document sets
3. **Document IDs**: Use unique, stable document IDs for reliable updates/deletes
4. **Chunking**: Adjust `chunkSize` and `chunkOverlap` based on document type for optimal retrieval
5. **Caching**: Use `rebuildDocumentCache` after bulk ingestion for improved performance
6. **Backups**: Use `backupCollection` before destructive operations like `deleteCollection`

---

## Testing Connection

To verify server connectivity:

```bash
curl -X POST http://localhost:8080/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"listCollections","id":1}'
```

Expected response: JSON with `success: true` and collections array.
