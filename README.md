# AI Study Planner Agent

An AI agent built with **n8n** and **Google Gemini** that turns a student's exam details into a complete study plan, then schedules the study sessions directly on **Google Calendar**.



https://github.com/user-attachments/assets/42dc0aaa-698e-4ea1-8684-b36fc462c3b4



## What it does

Tell the agent about your exam in plain language, for example:

> "I have a physics exam in 12 days, 3 hours a day, weak at thermodynamics."

The agent then:

1. **Asks only for missing details** (subject, exam date, hours per day, weak topics).
2. **Builds a day-by-day study schedule** that puts weak topics early, adds buffer days, and ends with a revision-only day.
3. **Generates a revision checklist** of the key concepts to confirm before the exam.
4. **Creates a 5-question practice quiz** with a separate answer key.
5. **Gives 3 study tips** tailored to the subject.
6. **Offers to add the sessions to Google Calendar.** After you confirm, it checks your calendar for conflicts and creates one event per study session.
7. **Adapts as you go**: say "I fell behind on day 3" and it updates the remaining plan.

## Screenshots

| Study plan | Calendar result |
|---|---|
| ![Plan](docs/screenshots/plan.png) | ![Calendar](docs/screenshots/calendar.png) |

| n8n workflow |
|---|
| ![Workflow](docs/screenshots/workflow.png) |

## How it works

The workflow has 7 nodes:

| Node | Type | Purpose |
|---|---|---|
| When chat message received | Chat Trigger | Provides the chat interface and passes each message to the agent |
| AI Agent | AI Agent | The brain: follows a detailed system prompt to gather info, plan, and use tools |
| Google Gemini Chat Model | Language model | Gemini generates the responses |
| Simple Memory | Memory | Remembers the last 15 messages so the conversation stays coherent |
| Calculator | Tool | Verifies hour totals and any math, instead of trusting the model's arithmetic |
| Check Calendar | Google Calendar tool | Reads existing events to find free slots and avoid conflicts |
| Create Study Event | Google Calendar tool | Creates one calendar event per study session |

```
Chat message -> AI Agent <- Gemini model
                  ^   ^ ^
                  |   | +-- Simple Memory
                  |   +---- Calculator
                  +-------- Check Calendar / Create Study Event
```

## Tech stack

- [n8n](https://n8n.io) (Community Edition, self-hosted)
- Google Gemini API (via Google AI Studio)
- Google Calendar API (OAuth2)

## Setup

### 1. Prerequisites

- Node.js or Docker
- A Gemini API key from [Google AI Studio](https://aistudio.google.com)
- A Google account (for Calendar)

### 2. Run n8n

```bash
npx n8n
```

or with Docker:

```bash
docker run -it --rm -p 5678:5678 n8nio/n8n
```

Then open `http://localhost:5678`.

### 3. Import the workflow

1. In n8n, create a new workflow.
2. Open the **⋯ menu > Import from file** and select `workflow/study-planner-agent.json`.

### 4. Add your Gemini credential

Open the **Google Gemini Chat Model** node, create a new **Google Gemini (PaLM) API** credential, and paste your API key.

### 5. Set up Google Calendar (one time)

1. In [Google Cloud Console](https://console.cloud.google.com), create a project and enable the **Google Calendar API**.
2. Open **Google Auth Platform**, click **Get started**, choose **External** as the audience, and finish the wizard.
3. Under **Audience > Test users**, add your own Google account.
4. Under **Clients**, create an **OAuth client ID** of type **Web application**.
5. In n8n, open **Check Calendar**, create a **Google Calendar OAuth2 API** credential, and copy the **OAuth Redirect URL** it shows.
6. Paste that URL into **Authorized redirect URIs** on the Google OAuth client, then copy the **Client ID** and **Client Secret** back into n8n.
7. Click **Sign in with Google** and approve access.
8. Select the same credential in **Create Study Event**.

> The node names `Check Calendar` and `Create Study Event` must stay exactly as they are, because the agent's system prompt refers to them.

### 6. Try it

Click **Open chat** in the workflow editor and send a message such as:

> "Maths exam in 5 days, 2 hours a day, weak at algebra."

To use the chat outside the editor, enable **Make Chat Publicly Available** on the Chat Trigger node and activate the workflow.

## Example prompts

- "I have a chemistry exam in 2 weeks, 90 minutes a day, struggling with organic chemistry."
- "Exam in 4 days, I can study evenings only, subjects: biology and statistics."
- "I fell behind on day 2, can you adjust the rest of the plan?"
- "Give me 5 harder quiz questions on thermodynamics."

## Design decisions

- **Confirmation before writing to the calendar.** The agent never creates events until the user explicitly agrees, and it has no tool for editing or deleting events.
- **Conflict checking first.** It reads the existing calendar for the plan's date range and moves sessions that clash.
- **Calculator tool for arithmetic.** Language models can miscount, so totals such as study hours are verified with a tool.
- **Structured output.** The system prompt defines the exact sections of every plan, so responses are consistent.
- **Plain-text formulas.** Math is written with Unicode symbols (for example `ΔU = Q − W`) because the n8n chat window does not render LaTeX.

## Challenges and fixes

- **Prompt expressions in n8n.** The system prompt injects today's date with an n8n expression. Literal curly braces inside an expression-enabled field cause an "invalid syntax" error, so the prompt avoids them.
- **Raw template text in answers.** When the field was not in Expression mode, the model printed template syntax instead of real dates. Fixed by enabling Expression mode and explicitly instructing the model to always write concrete dates.
- **LaTeX showing as raw symbols.** Fixed by instructing the model to use plain-text math.
- **Wrong hour totals.** The model counted a rest day as study time, so the prompt now requires the Calculator tool and excludes rest days.

## Limitations and ideas

- Google OAuth tokens for apps in "Testing" mode can expire after about 7 days, so you may need to sign in again.
- The free Gemini tier has rate limits.
- Possible next steps: log plans and progress to Google Sheets, send reminders by email or Telegram, support uploading a syllabus, and track quiz scores over time.

## License

MIT License. See [LICENSE](LICENSE).
