# Agentic RAG

A TypeScript-based Retrieval Augmented Generation (RAG) system built with Langbase SDK. This project demonstrates how to create an AI-powered support system that retrieves relevant information from a knowledge base and generates contextual responses using AI agents.

## Features

- **Memory Agent**: Retrieves relevant document chunks from a Langbase memory based on user queries
- **AI Support Agent**: Generates contextual responses using retrieved information with proper source citations
- **Document Management**: Upload and manage documents in Langbase memory
- **Pipe Management**: Create and configure Langbase pipes for AI interactions
- **Source Citation**: Automatically cites sources in responses with proper formatting

## Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v16 or higher recommended)
- **npm** or **yarn** package manager
- **Langbase Account**: Sign up at [Langbase](https://langbase.com) to get your API key

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd agentic-rag
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:
```bash
cp .env.example .env  # If you have an example file, or create .env manually
```

4. Add your Langbase API key to the `.env` file:
```env
LANGBASE_API_KEY=your_langbase_api_key_here
```

## Configuration

### Environment Variables

Create a `.env` file in the root directory with the following variable:

- `LANGBASE_API_KEY`: Your Langbase API key (required)

You can obtain your API key from your Langbase dashboard after signing up.

**Important**: Never commit your `.env` file to version control. It's already included in `.gitignore` for security.

## Project Structure

```
agentic-rag/
├── index.ts              # Main entry point - demonstrates the RAG workflow
├── agents.ts             # Core agent functions (memory retrieval and AI support)
├── create-memory.ts      # Utility script to create Langbase memory
├── create-pipe.ts        # Utility script to create Langbase pipe
├── upload-docs.ts        # Utility script to upload documents to memory
├── docs/                 # Documentation files
│   ├── agent-architectures.txt
│   └── langbase-faq.txt
├── package.json          # Project dependencies and configuration
└── README.md             # This file
```

### Key Files

- **`index.ts`**: Main application entry point that demonstrates the complete RAG workflow
- **`agents.ts`**: Contains the core agent functions:
  - `runMemoryAgent()`: Retrieves relevant chunks from memory
  - `runAiSupportAgent()`: Generates AI responses with context
- **`create-memory.ts`**: One-time setup script to create a Langbase memory named "knowledge-base"
- **`create-pipe.ts`**: One-time setup script to create the "ai-support-agent" pipe
- **`upload-docs.ts`**: Script to upload documents from the `docs/` folder to the memory
- **`docs/`**: Contains documentation files that serve as the knowledge base

## Usage

### Initial Setup

Before running the main application, you need to set up your Langbase memory and pipe:

#### 1. Create the Memory

Run the script to create a Langbase memory:

```bash
npx ts-node create-memory.ts
```

This creates a memory named "knowledge-base" with the OpenAI text-embedding-3-large model.

#### 2. Create the Pipe

Run the script to create the AI support agent pipe:

```bash
npx ts-node create-pipe.ts
```

This creates a pipe named "ai-support-agent" that will be used for generating responses.

#### 3. Upload Documents

Upload your documentation files to the memory:

```bash
npx ts-node upload-docs.ts
```

This uploads:
- `docs/agent-architectures.txt` - Agent architecture documentation
- `docs/langbase-faq.txt` - Langbase FAQ documentation

### Running the Main Application

After completing the initial setup, you can run the main application:

```bash
npx ts-node index.ts
```

The application will:
1. Query the memory for relevant chunks based on the question "What is agent parallelization?"
2. Retrieve the top 4 most relevant chunks
3. Generate an AI response using the retrieved context
4. Display the completion with proper source citations

### Customizing Queries

To ask different questions, modify the `query` variable in `index.ts`:

```typescript
const query = "Your question here";
```

## Code Examples

### Using the Memory Agent

```typescript
import { runMemoryAgent } from "./agents";

const chunks = await runMemoryAgent("What is agent parallelization?");
// Returns an array of MemoryRetrieveResponse objects with relevant chunks
```

### Using the AI Support Agent

```typescript
import { runAiSupportAgent } from "./agents";

const completion = await runAiSupportAgent({
  chunks: retrievedChunks,
  query: "What is agent parallelization?",
});
// Returns a string with the AI-generated response including source citations
```

### Complete Workflow Example

```typescript
import { runMemoryAgent, runAiSupportAgent } from "./agents";

async function queryKnowledgeBase(question: string) {
  // Step 1: Retrieve relevant chunks
  const chunks = await runMemoryAgent(question);
  
  // Step 2: Generate AI response with context
  const response = await runAiSupportAgent({
    chunks,
    query: question,
  });
  
  return response;
}

// Usage
const answer = await queryKnowledgeBase("How do I create a memory in Langbase?");
console.log(answer);
```

## API Reference

### `runMemoryAgent(query: string)`

Retrieves relevant document chunks from the Langbase memory based on a query.

**Parameters:**
- `query` (string): The search query to find relevant chunks

**Returns:**
- `Promise<MemoryRetrieveResponse[]>`: Array of memory chunks with text, metadata, and source information

**Example:**
```typescript
const chunks = await runMemoryAgent("agent architecture");
console.log(chunks[0].text); // Text content of the chunk
```

### `runAiSupportAgent({ chunks, query })`

Generates an AI-powered response using retrieved chunks as context.

**Parameters:**
- `chunks` (MemoryRetrieveResponse[]): Array of retrieved memory chunks
- `query` (string): The user's question

**Returns:**
- `Promise<string>`: AI-generated response with source citations

**Example:**
```typescript
const response = await runAiSupportAgent({
  chunks: retrievedChunks,
  query: "What is RAG?",
});
```

## Scripts Reference

### `create-memory.ts`

**Purpose**: Creates a new Langbase memory for storing and retrieving documents.

**When to run**: Once during initial setup, or when you need to create a new memory.

**What it does**:
- Creates a memory named "knowledge-base"
- Configures it with OpenAI's text-embedding-3-large embedding model
- Prints the created memory details

### `create-pipe.ts`

**Purpose**: Creates a Langbase pipe (AI agent) for generating responses.

**When to run**: Once during initial setup, or when you need to create a new pipe.

**What it does**:
- Creates a pipe named "ai-support-agent"
- Sets up the system prompt for the AI assistant
- Prints the created pipe details

### `upload-docs.ts`

**Purpose**: Uploads documentation files to the Langbase memory.

**When to run**: After creating the memory, and whenever you want to add new documents.

**What it does**:
- Reads files from the `docs/` directory
- Uploads them to the "knowledge-base" memory
- Adds metadata (category, topic) to each document
- Prints upload status for each file

## Documentation Files

The `docs/` folder contains the knowledge base documents:

- **`agent-architectures.txt`**: Comprehensive documentation about agent architectures, patterns, and best practices
- **`langbase-faq.txt`**: Frequently asked questions about Langbase platform and usage

These files are uploaded to the Langbase memory and used as the source of truth for answering queries.

## Troubleshooting

### API Key Errors

**Error**: `LANGBASE_API_KEY is not defined` or `Invalid API key`

**Solution**:
1. Ensure you have created a `.env` file in the root directory
2. Verify your API key is correctly set: `LANGBASE_API_KEY=your_key_here`
3. Make sure there are no extra spaces or quotes around the API key
4. Restart your terminal/IDE after creating/modifying the `.env` file

### Memory Not Found

**Error**: Memory "knowledge-base" not found

**Solution**:
1. Run `npx ts-node create-memory.ts` to create the memory
2. Verify the memory name matches exactly: "knowledge-base"
3. Check your Langbase dashboard to confirm the memory exists

### Pipe Not Found

**Error**: Pipe "ai-support-agent" not found

**Solution**:
1. Run `npx ts-node create-pipe.ts` to create the pipe
2. Verify the pipe name matches exactly: "ai-support-agent"
3. Check your Langbase dashboard to confirm the pipe exists

### No Relevant Chunks Returned

**Issue**: The memory agent returns empty results or irrelevant chunks

**Solution**:
1. Ensure documents have been uploaded: `npx ts-node upload-docs.ts`
2. Try rephrasing your query with different keywords
3. Check that the documents contain relevant information
4. Verify the memory contains documents in your Langbase dashboard

### TypeScript Compilation Errors

**Error**: Cannot find module or type errors

**Solution**:
1. Ensure all dependencies are installed: `npm install`
2. Check that you're using Node.js v16 or higher
3. Verify TypeScript is installed: `npm install -g typescript` or use `npx ts-node`

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request. When contributing:

1. Follow the existing code style
2. Add comments for complex logic
3. Test your changes thoroughly
4. Update documentation as needed

## License

This project is licensed under the ISC License.

