# Mirqat

RAG system over Hanbali fiqh, hadith and modern Saudi fatwa collections, in Arabic and English. Live at [mirqat.app](https://mirqat.app). Coming soon on iOS.

Ask a question and Mirqat answers from the books, citing the book, volume and page for each point. If the books don't cover the question, it says so. It's a research aid for reading the sources and does not issue fatwas.

## How it works

- Each point in an answer has to quote the passage it cites word for word. A point whose quote can't be found in that passage is dropped.
- If the main conclusion isn't supported by the passages, Mirqat doesn't answer.
- A final check reads each answer against the passages it cites. On 148 questions run through the live system and graded blind, answers with no serious errors went from 80% to 94%.
- You can upload your own books and ask questions over them alongside the library.

## Built with

Python, FastAPI, PostgreSQL, pgvector, Gemini, Docker, Next.js, React Native, Expo
