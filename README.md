## Study Planner Workflow (n8n)

**Problem:** Students have many assignments and often do not see when a week is too busy.
**Who it helps:** Students.
**Input:** A text with assignments, due dates, hours needed, and free hours.
**Output:** A task checklist and a status: OK, OVERLOADED, or NEEDS REVIEW.

### How it works
1. Manual Trigger + Edit Fields: sample input
2. Basic LLM Chain (Anthropic): extracts tasks as JSON
3. Code node: checks the data and adds up hours
4. If node: sends incomplete or unclear cases to NEEDS REVIEW
5. Code node: makes the final checklist

### Tool roles
- n8n: runs the workflow
- Claude (claude-sonnet-5-5): reads the text and extracts tasks
- Codex / Claude Chat: helped me build and fix

### Versions
- Model: claude-sonnet-5-5 (Anthropic API)
- n8n: 2.35.7
- Node.js: v22.23.5
- Python: 3.14.4
- Codex: 0.172.0

### Setup
1. Open the repo in VS Code and select **Reopen in Container**.
2. In the container terminal:
   cd /data/automation
   npm ci
   N8N_USER_FOLDER=/data/.runtime/n8n N8N_LISTEN_ADDRESS=127.0.0.1 npx n8n start
3. Open port 5678 and create a local owner account.
4. Import `workflows/my-workflow.json` (menu → Import from file).
5. Create an **Anthropic credential** with your own API key and select it in the Anthropic Chat Model node.

### Limitations
- Sample data only; the AI can make mistakes.
- Dates are text, not checked against a real calendar.
- ___

### What AI helped build vs. what I checked
- AI helped: ___
- I checked: ___ (I ran 3 tests and wrote the results in `evidence/test-results.md`)