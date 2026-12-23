# Hi, I'm Mustafa 👋

I build Python APIs and AI tools for working with documents. I'm interested in how people can check an AI answer against the original source.

## [DocuMind AI](https://github.com/mustafadmrhnx/documind-api)

Ask a question about a PDF, watch the answer stream in, then open the cited passage to check it.

- **Retrieval** · DocuMind keeps page numbers when splitting a PDF into searchable chunks. It checks quoted passages against the text sent to Gemini.
- **Backend** · FastAPI streams answers over Server-Sent Events. SQLAlchemy scopes document queries to the signed-in user.
- **Testing** · GitHub Actions runs the SQLite suite and a separate integration test with PostgreSQL, pgvector and Redis.

[Explore the architecture](https://github.com/mustafadmrhnx/documind-api#belge-sohbeti) · [Read the tests](https://github.com/mustafadmrhnx/documind-api/tree/main/tests) · [View CI runs](https://github.com/mustafadmrhnx/documind-api/actions/workflows/ci.yml)

## What I'm learning next

I'm learning how to deploy and monitor a FastAPI service. My next milestone is to measure how quickly DocuMind starts responding to a question and how long it takes to finish the answer.
