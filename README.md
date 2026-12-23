# AI Task Manager — n8n Automation

## Project Overview

An AI-powered task management assistant designed for
a small bakery business.

The assistant understands natural language and allows
users to create, retrieve, and complete tasks through
a conversational chat interface.

## Business Problem

Small business owners manage multiple daily tasks,
including inventory, supplier orders, customer requests,
and operational activities.

This project demonstrates how AI automation can
simplify task management and reduce manual work.

## Key Features

- Natural language task management
- AI-powered tool selection
- Automatic task creation
- Retrieval of incomplete tasks
- Task completion using unique IDs
- Persistent structured data storage
- Modular and reusable workflows
- Ukrainian-language chat interaction

## Technology Stack

- n8n
- AI Agent
- OpenRouter
- Large Language Models (LLMs)
- n8n Data Tables
- Docker Desktop
- JSON
- Prompt Engineering

## System Architecture

User Message
    |
    v
Chat Trigger
    |
    v
AI Agent + OpenRouter Chat Model
    |
    +-- Add Task
    +-- List Tasks
    +-- Complete Task
            |
            v
       Data Table

## Main Workflow

The AI Agent analyzes user requests and selects
the appropriate subworkflow based on user intent.

![AI Agent Workflow](screenshots/02-ai-agent-workflow.png)

## Subworkflows

| Workflow | Purpose |
|---|---|
| Add Task | Creates a new incomplete task |
| List Tasks | Retrieves incomplete tasks |
| Complete Task | Updates task status by ID |

## Data Storage

Tasks are stored in an n8n Data Table named `tasks`.

| Field | Data Type |
|---|---|
| id | Auto-generated ID |
| task_description | String |
| is_finished | Boolean |
| createdAt | Timestamp |
| updatedAt | Timestamp |

![Data Table](screenshots/01-data-table.png)

## Functional Testing

### 1. Add Task

The agent identifies the user's intent and creates
a new task in the Data Table.

![Add Task](screenshots/03-add-task-test.png)

### 2. List Tasks

The agent retrieves incomplete tasks.

![List Tasks](screenshots/04-list-tasks-test.png)

### 3. Complete Task

The agent retrieves the task list, identifies the
matching task ID, and updates its completion status.

![Complete Task](screenshots/05-complete-task-test.png)

### 4. Final Verification

Completed tasks are excluded from the list
of incomplete tasks.

![Final Test](screenshots/06-final-test.png)

## Installation and Setup

1. Install and run n8n locally or on a server.
2. Configure OpenRouter credentials.
3. Create the `tasks` Data Table.
4. Add `task_description` and `is_finished` columns.
5. Import the three subworkflows from `workflows/`.
6. Configure the Data Table references.
7. Import the main AI Agent workflow.
8. Reconnect the three subworkflow tools.
9. Select a model that supports tool calling.
10. Open the chat and test the automation.

## Deployment

This project was developed and tested using
a self-hosted n8n instance running locally
through Docker Desktop.

A public live demo is not currently available.

## Skills Demonstrated

- AI Agent Development
- Workflow Automation
- Tool Calling
- Prompt Engineering
- Natural Language Processing
- Structured Data Management
- Modular Workflow Architecture
- Functional Testing
- Self-hosted Automation
- Technical Documentation

## Future Improvements

- Task priorities and categories
- Deadline management
- Automated reminders
- Telegram integration
- Multi-user support
- Conversation memory
- Cloud deployment
- Authentication and access control

## Project Status

Completed and functionally tested locally.

## Educational Background

Developed as a practical project during
the AI Automator program at GoIT.