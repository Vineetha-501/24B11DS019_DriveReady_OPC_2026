# Day 6 - Workflows, Planning and LangGraph

## Project: StudentMate AI

### Overview
StudentMate AI was enhanced with a LangGraph workflow that classifies student messages and routes them to the appropriate specialized agent or response handler.

### Completed Activities
- Explored workflows vs. AI agents
- Learned planning techniques
- Created a message intent classifier using structured output
- Defined workflow state using `TypedDict`
- Created specialized Study and Knowledge agents
- Built workflow nodes using LangGraph
- Implemented conditional routing
- Connected nodes using edges
- Visualized the workflow graph
- Tested all three routing paths
- Used streaming to observe workflow execution

### Workflow Architecture
1. **Start:** Receives the student's message.
2. **Classify:** Identifies the message intent.
3. **Study:** Handles percentage calculations and study-break suggestions.
4. **Knowledge:** Answers academic questions using the ChromaDB knowledge base.
5. **Other:** Handles greetings and unrelated messages.
6. **End:** Returns the response.

### Technologies Used
- Python
- LangChain
- LangGraph
- Groq LLM
- ChromaDB
- Pydantic
- Google Colab

### Test Cases
| Input | Expected Route |
|---|---|
| Calculate percentage (450/500) | Study |
| Explain inheritance in Python | Knowledge |
| Hello StudentMate! | Other |

### Main Outcome
Built a conditional workflow for StudentMate AI using LangGraph, enabling intelligent message classification and routing to specialized handlers.

### Notebook
`Day6_StudentMate_AI_Workflows.ipynb`
