# LLM Ingestion Framework

This framework provides a basic structure for managing and monetizing website content for Large Language Models (LLMs) and AI agents, based on the IAB Tech Lab's "LLMs and AI Agents Integration Framework".

## File Structure

- `robots.txt`: Instructions for web crawlers and AI bots, specifying access rules.
- `llms.txt`: A markdown file providing LLM-friendly information about the website, its content, and structure.
- `content-metadata.json`: A JSON file that describes the website's content categories, formats, and other metadata for AI agents.
- `content-access-rules.html`: A human-readable page that outlines the terms of use for accessing the website's content via automated means.
- `package.json`: Defines the project's Node.js dependencies.
- `server.js`: A simple Express.js server that implements a basic version of the LLM Ingest API.

## Getting Started

1.  **Install dependencies:**
    ```bash
    npm install
    ```

2.  **Start the server:**
    ```bash
    node server.js
    ```

The server will start on port 3000 and provide the following API endpoints:

- `GET /info`: Returns the content of `content-metadata.json`.
- `POST /query`: A placeholder endpoint to handle content queries from AI agents.
