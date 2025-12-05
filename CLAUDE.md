---
name: obsidian-semantic-search
description: Build and maintain a semantic search system for Obsidian vaults. Use when the user wants to create, configure, or troubleshoot semantic search over their notes using Bedrock embeddings and LanceDB. Triggers on requests about semantic search, vector search, embedding notes, or finding similar content in Obsidian.
---

# Obsidian Semantic Search

Build a local semantic search system for Obsidian vaults using AWS Bedrock for embeddings and LanceDB for vector storage. Search via MCP server for Claude, sync via minimal Obsidian plugin.

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Obsidian Vault                       │
│  ┌─────────────────────────────────────────────────┐   │
│  │  Sync Plugin (TypeScript)                       │   │
│  │  - Trigger full/incremental reindex             │   │
│  │  - Index current note                           │   │
│  │  - Status bar: last sync time                   │   │
│  └──────────────────────┬──────────────────────────┘   │
└─────────────────────────┼───────────────────────────────┘
                          │ HTTP POST
                          ▼
┌─────────────────────────────────────────────────────────┐
│              Python Backend (runs locally)              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐ │
│  │ HTTP API    │  │ MCP Server  │  │ Indexer         │ │
│  │ (sync only) │  │ (search)    │  │ - chunking      │ │
│  │ :8765       │  │             │  │ - hashing       │ │
│  └──────┬──────┘  └──────┬──────┘  └────────┬────────┘ │
│         │                │                  │          │
│         └────────────────┴──────────────────┘          │
│                          │                             │
│                          ▼                             │
│  ┌─────────────────────────────────────────────────┐   │
│  │ LanceDB (file-based vector store)               │   │
│  └─────────────────────────────────────────────────┘   │
└─────────────────────────┼───────────────────────────────┘
                          │
                          ▼
              ┌───────────────────────┐
              │ AWS Bedrock           │
              │ Titan Embeddings V2   │
              └───────────────────────┘
```

**Search**: Claude via MCP tools
**Sync**: Obsidian plugin triggers, Python backend executes

## Components

### 1. Embedding Service

Use AWS Bedrock Titan Embeddings V2:
- Model ID: `amazon.titan-embed-text-v2:0`
- Dimensions: 1024 (default) or 256/512 for smaller index
- Cost: ~$0.0001 per 1K tokens

```python
import boto3
import json

bedrock = boto3.client("bedrock-runtime", region_name="eu-west-1")

def get_embedding(text: str, dimensions: int = 1024) -> list[float]:
    response = bedrock.invoke_model(
        modelId="amazon.titan-embed-text-v2:0",
        body=json.dumps({
            "inputText": text,
            "dimensions": dimensions,
            "normalize": True
        })
    )
    return json.loads(response["body"].read())["embedding"]
```

### 2. Vector Store (LanceDB)

File-based vector database, no server process required.

```python
import lancedb
from pathlib import Path

db = lancedb.connect(Path.home() / ".obsidian-search" / "vectors.lance")

# Create table
db.create_table("notes", data=[
    {
        "id": "path/to/note.md",
        "text": "chunk content",
        "vector": embedding,
        "metadata": {"title": "Note Title", "tags": ["tag1", "tag2"]}
    }
])

# Search
results = db.open_table("notes").search(query_embedding).limit(10).to_list()
```

### 3. Indexing Pipeline

#### Chunking Strategy

Split notes intelligently to preserve context:
1. Split on H2 headings as natural boundaries
2. Fall back to paragraph splitting for long sections
3. Keep chunks between 200-1000 tokens
4. Include note title and path in each chunk for context

#### Incremental Sync

Track file modifications to avoid re-embedding unchanged content:
1. Store file hash and mtime in LanceDB metadata
2. On sync: compare current files against stored hashes
3. Re-embed only changed/new files
4. Remove embeddings for deleted files

```python
import hashlib
from pathlib import Path

def file_hash(path: Path) -> str:
    return hashlib.md5(path.read_bytes()).hexdigest()

def needs_reindex(path: Path, stored_hash: str | None) -> bool:
    return stored_hash is None or file_hash(path) != stored_hash
```

### 4. MCP Server

Expose semantic search as MCP tools for Claude.

#### Required Tools

**semantic_search**: Find notes by meaning
- Input: `query` (string), `limit` (int, default 5)
- Output: List of matching chunks with scores, paths, and context

**similar_notes**: Find notes similar to a given note
- Input: `filepath` (string), `limit` (int, default 5)
- Output: List of similar notes with scores

**reindex**: Trigger full or incremental reindex
- Input: `full` (bool, default false)
- Output: Status message with counts

#### MCP Server Structure

```
obsidian-semantic-search/
├── backend/
│   ├── pyproject.toml
│   └── src/
│       └── obsidian_semantic_search/
│           ├── __init__.py
│           ├── server.py      # MCP server entry point
│           ├── api.py         # HTTP API (FastAPI)
│           ├── embeddings.py  # Bedrock client
│           ├── indexer.py     # Chunking and sync logic
│           └── search.py      # LanceDB queries
├── plugin/
│   ├── manifest.json
│   ├── main.ts
│   └── package.json
└── README.md
```

## Obsidian Sync Plugin

Minimal plugin (~200 lines TypeScript) that triggers sync operations.

### Features

1. **Command: Reindex Vault** - Full reindex of all notes
2. **Command: Reindex Current Note** - Index just the active file
3. **Command: Incremental Sync** - Index only changed files
4. **Status Bar Item** - Shows last sync time and status

### Plugin Structure

```
obsidian-semantic-sync/
├── manifest.json
├── main.ts
├── styles.css (optional)
└── package.json
```

### Core Implementation

```typescript
import { Plugin, Notice } from 'obsidian';

const API_URL = 'http://localhost:8765';

export default class SemanticSyncPlugin extends Plugin {
  statusBarItem: HTMLElement;

  async onload() {
    this.statusBarItem = this.addStatusBarItem();
    this.updateStatus('idle');

    this.addCommand({
      id: 'reindex-vault',
      name: 'Semantic Search: Reindex Vault',
      callback: () => this.triggerSync('full')
    });

    this.addCommand({
      id: 'reindex-current',
      name: 'Semantic Search: Index Current Note',
      callback: () => this.indexCurrentNote()
    });

    this.addCommand({
      id: 'incremental-sync',
      name: 'Semantic Search: Incremental Sync',
      callback: () => this.triggerSync('incremental')
    });
  }

  async triggerSync(mode: 'full' | 'incremental') {
    this.updateStatus('syncing');
    try {
      const response = await fetch(`${API_URL}/sync`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ mode })
      });
      const result = await response.json();
      new Notice(`Indexed ${result.indexed} notes`);
      this.updateStatus('idle', new Date());
    } catch (e) {
      new Notice('Sync failed: is backend running?');
      this.updateStatus('error');
    }
  }

  async indexCurrentNote() {
    const file = this.app.workspace.getActiveFile();
    if (!file) { new Notice('No active file'); return; }
    
    try {
      await fetch(`${API_URL}/index-file`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ path: file.path })
      });
      new Notice(`Indexed: ${file.basename}`);
    } catch (e) {
      new Notice('Index failed: is backend running?');
    }
  }

  updateStatus(state: 'idle' | 'syncing' | 'error', lastSync?: Date) {
    const icon = state === 'syncing' ? '⟳' : state === 'error' ? '⚠' : '✓';
    const time = lastSync ? lastSync.toLocaleTimeString() : '';
    this.statusBarItem.setText(`${icon} ${time}`);
  }
}
```

### manifest.json

```json
{
  "id": "semantic-sync",
  "name": "Semantic Sync",
  "version": "0.1.0",
  "minAppVersion": "1.0.0",
  "description": "Trigger semantic search indexing",
  "author": "Your Name",
  "isDesktopOnly": true
}
```

## HTTP API (Sync Endpoints)

Lightweight HTTP server bundled with Python backend. Separate from MCP.

### Endpoints

**POST /sync**
```json
// Request
{ "mode": "full" | "incremental" }

// Response
{ "status": "ok", "indexed": 42, "skipped": 358, "duration_ms": 1234 }
```

**POST /index-file**
```json
// Request
{ "path": "folder/note.md" }

// Response
{ "status": "ok", "chunks": 3 }
```

**GET /status**
```json
// Response
{
  "status": "ok",
  "last_sync": "2025-01-15T10:30:00Z",
  "total_notes": 400,
  "total_chunks": 1200
}
```

### Implementation (FastAPI)

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class SyncRequest(BaseModel):
    mode: str = "incremental"

class IndexFileRequest(BaseModel):
    path: str

@app.post("/sync")
async def sync(req: SyncRequest):
    result = indexer.sync(full=(req.mode == "full"))
    return {"status": "ok", **result}

@app.post("/index-file")
async def index_file(req: IndexFileRequest):
    chunks = indexer.index_single_file(req.path)
    return {"status": "ok", "chunks": chunks}

@app.get("/status")
async def status():
    return indexer.get_status()
```

## Configuration

Store config in `~/.config/obsidian-semantic-search/config.toml`:

```toml
[vault]
path = "/path/to/obsidian/vault"
exclude_patterns = [".obsidian", ".trash", "templates"]

[bedrock]
region = "eu-west-1"
model_id = "amazon.titan-embed-text-v2:0"
dimensions = 1024

[storage]
db_path = "~/.obsidian-search/vectors.lance"
```

## Dependencies

### Python Backend

```toml
[project]
dependencies = [
    "lancedb>=0.6",
    "boto3>=1.34",
    "mcp>=1.0",
    "fastapi>=0.110",
    "uvicorn>=0.29",
    "tomli>=2.0",
]
```

### Obsidian Plugin

```json
{
  "devDependencies": {
    "@types/node": "^20.0.0",
    "obsidian": "^1.5.0",
    "typescript": "^5.4.0",
    "esbuild": "^0.20.0"
  }
}
```

## Implementation Order

### Phase 1: Python Backend

1. **Embeddings module**: Bedrock client with retry logic and batching
2. **Indexer**: Chunking, hashing, and sync logic
3. **Search**: LanceDB queries and result formatting
4. **HTTP API**: FastAPI endpoints for sync triggers
5. **MCP Server**: Tool definitions and handlers
6. **Config**: TOML loading and validation
7. **CLI**: Manual reindex and status commands

### Phase 2: Obsidian Plugin

1. **Scaffold**: manifest.json, package.json, tsconfig
2. **Commands**: Register sync commands
3. **HTTP Client**: Call backend API
4. **Status Bar**: Display sync status
5. **Build**: esbuild config for single main.js output

### Running the System

```bash
# Terminal 1: Start backend (serves both HTTP API and MCP)
cd backend
uvicorn obsidian_semantic_search.api:app --port 8765

# Claude Desktop config (claude_desktop_config.json)
{
  "mcpServers": {
    "obsidian-semantic": {
      "command": "python",
      "args": ["-m", "obsidian_semantic_search.server"],
      "cwd": "/path/to/backend"
    }
  }
}
```

## Cost Estimate

For a vault of ~500 notes averaging 1000 tokens each:
- Initial indexing: ~500K tokens = $0.05
- Monthly updates (assuming 20% churn): ~100K tokens = $0.01
- Queries: negligible (query text only)

Total: under €1/year for typical personal vault.

## Testing

### Backend

1. Create test vault with sample notes
2. Verify chunking produces sensible splits
3. Test incremental sync detects changes correctly
4. Validate search returns relevant results
5. Test HTTP API endpoints with curl
6. Confirm MCP tools work in Claude Desktop/Code

### Plugin

1. Load plugin in Obsidian dev vault
2. Verify commands appear in command palette
3. Test sync triggers (check backend logs)
4. Confirm status bar updates correctly
5. Test error handling when backend is down
