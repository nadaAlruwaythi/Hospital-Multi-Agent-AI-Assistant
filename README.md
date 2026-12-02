# Hospital-Multi-Agent-AI-Assistant
1. Project Overview  The Hospital Multi-Agent AI Assistant is an AI-powered system that helps patients book appointments, retrieve patient information, answer hospital-related questions, and identify potentially urgent medical cases.

The system uses multiple specialized AI agents coordinated through LangGraph.

# 2. Project Structure

agents/: Contains the specialized AI agents.

tools/: Contains database, appointment, and security tools.

workflow/: Contains the LangGraph workflow.

tests/: Contains system testing scenarios.

logs/: Stores execution logs.

main.py: Main application entry point.

# 3. Architecture Diagram

The system consists of a Coordinator Agent, Appointment Agent, Patient Information Agent, Medical Triage Agent, and Reviewer Agent.

The Coordinator delegates tasks to specialized agents, while the Reviewer validates the results before the final response.

# 4. Workflow

User submits a request.

Coordinator analyzes and classifies the request.

The appropriate agent is activated.

The agent uses the required tools.

Reviewer validates the result.

Urgent cases are escalated to human staff.

Final response is returned to the user.

# 5. Agents and Their Roles

Coordinator Agent: Manages the workflow and delegates tasks.

Appointment Agent: Handles appointment booking and availability.

Patient Information Agent: Retrieves authorized patient information.

Medical Triage Agent: Identifies potentially urgent cases.

Reviewer Agent: Checks accuracy and safety.

# 6. Technologies and AI Tools

Python

LangChain

LangGraph

OpenAI API / ChatGroq

SQLite

GitHub

# 7. SDAIA Academy
This project is part of the Applied Natural Language Processing program at SDAIA Academy
