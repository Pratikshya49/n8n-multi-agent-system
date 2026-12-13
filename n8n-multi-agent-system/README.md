# n8n Multi-Agent Course Generation System

An n8n multi-agent workflow (`Multi-Agent Building`) that automates end-to-end course creation—from curriculum planning and web-backed research to content generation, automated QA critique, human-in-the-loop approvals via Gmail, and formatted Google Docs delivery.

## Repository Structure

```text
n8n-multi-agent-system/
│
├── workflows/
│   └── Multi-Agent_Building.json
│
├── screenshots/
│   ├── workflow-overview.png      # (add your workflow overview screenshot)
│   └── workflow-execution.png     # (add your workflow execution screenshot)
│
├── README.md
└── .gitignore
```

## Workflow Architecture

1. **Trigger & Supervision**
   - **When chat message received**: Accepts the user's course goal.
   - **Supervisor Agent** (powered by `OpenRouter Chat Model` + `Supervisor Memory`): Coordinates the workflow and delegates planning.
2. **Curriculum Planning**
   - **Planner Agent** (powered by `OpenRouter Chat Model1` + `Structured Output Parser`): Produces a structured `lessons` list (title, learning objective, outline, expected outcome) and a shared `style_brief`.
   - **Split Out** & **Loop Over Items**: Processes lessons sequentially one at a time.
3. **Lesson Plan Human Approval**
   - **Send a message** (Gmail `sendAndWait` custom form) & **Approval on lesson structure**: Sends each lesson outline for approval; if declined, routes comments back to **Planner Agent** to revise that lesson.
4. **Research & Content Generation**
   - **Research Agent** (`OpenRouter Chat Model2` + `Google search in SerpApi`): Researches the lesson topic and returns structured findings with citations.
   - **Content Generation Agent** (`OpenRouter Chat Model3`): Drafts the full lesson in markdown strictly from the research findings and shared style brief.
5. **Automated QA Loop & Content Lead Review**
   - **QA Critic Agent** (`OpenRouter Chat Model4` + `Structured Output Parser1`): Evaluates accuracy, completeness, style adherence, and clarity (`pass` / `fail` with actionable feedback).
   - **QA Cycle Count**, **If QA Passed**, & **Cycle Limit**: Retries content generation up to 3 QA cycles before escalating to **Content Lead Approval** (Gmail `sendAndWait`).
   - If the Content Lead declines, **Content Lead Feedback** sends the comments back to **Content Generation Agent** for revision.
6. **Google Docs Formatting & Delivery**
   - **Create Google Doc** & **Get Doc**: Creates a new Google Doc in the target Drive folder and fetches its structure.
   - **Code in JavaScript** & **BatchUpdate Google Doc1**: Parses markdown (headings, lists, quotes, code blocks, bold/italic/inline code) into Google Docs API `batchUpdate` requests.
   - **Send a message1** (Final Doc Approval), **If1**, & **Send a message2**: Sends the formatted Google Doc link for final sign-off and emails delivery confirmation before advancing to the next lesson in **Loop Over Items**.

## Prerequisites & Setup

1. Import `workflows/Multi-Agent_Building.json` into your n8n instance.
2. Configure the required credentials in n8n:
   - **OpenRouter API** (`openRouterApi`) for the agent chat models
   - **SerpApi** (`serpApi`) for the Research Agent's Google Search tool
   - **Gmail OAuth2** (`gmailOAuth2`) for `sendAndWait` approval forms and delivery notifications
   - **Google Docs OAuth2** (`googleDocsOAuth2Api`) for creating and updating lesson documents
3. Update the recipient email addresses (`sendTo`) in the Gmail nodes and the target Google Drive `folderId` in **Create Google Doc** to match your environment.
4. Activate or run the workflow via the Chat Trigger.

## Screenshots

Add `workflow-overview.png` and `workflow-execution.png` to the `screenshots/` directory to document your n8n canvas and execution runs.
