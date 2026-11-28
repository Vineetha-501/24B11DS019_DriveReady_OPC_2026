# Day 5 - Memory and RAG

## Project: StudentMate AI

### Completed Activities
- Installed and configured ChromaDB
- Created a knowledge base with 19 student-related facts
- Stored and retrieved information using vector search
- Created the `search_knowledge` tool
- Integrated RAG with StudentMate AI
- Implemented conversation memory using LangGraph `InMemorySaver`
- Used thread IDs to maintain separate student conversations
- Tested memory isolation between students
- Tested knowledge retrieval
- Implemented hallucination prevention
- Created and executed automated test cases

## Main Project

Enhanced StudentMate AI with Retrieval-Augmented Generation (RAG) and conversation memory. The agent retrieves relevant academic information from ChromaDB, remembers individual student conversations, and avoids answering questions outside its knowledge base.

## Testing Results

- Initial test score: 4/5 (80%)
- Unknown-question retest: PASS
- Memory isolation: PASS
- Knowledge retrieval: PASS
