# Email Pipeline
> One status click triggers a fully automated email production system

## What it does
A Make.com automation that activates the moment a strategist 
clicks "Assign" in ClickUp. From that single action, the pipeline 
creates all production subtasks, pulls the correct brand context 
for the client, generates AI-drafted copy and graphic direction, 
and links every task together via the ClickUp API — before any 
team member opens their queue.

Currently running across 10 active clients, handling 100 emails 
per month, and saving an estimated 300 hours of coordination 
overhead every month.

## How it works
1. **Trigger** — ClickUp status change fires a webhook to Make.com
2. **Client identification** — Make filters by folder to identify 
   the client and pull the correct brand document
3. **AI generation** — Gemini generates starter copy and a 
   structured graphic design brief, written directly into the 
   correct subtasks
4. **Task creation** — Four linked subtasks are created and 
   assigned via the ClickUp API: Create Copy, Create Graphics, 
   Build in Klaviyo, Schedule
5. **Handoff** — Team members open their queues and everything 
   is already there

## Tech Stack
- **Orchestration:** Make.com
- **Trigger:** ClickUp webhook (status change)
- **AI generation:** Google Gemini
- **Task management:** ClickUp API
- **Context source:** Client brand documents (folder-mapped)

## Key Metrics
- 10 active clients running through the pipeline
- 100 emails per month processed end-to-end
- ~3 hours saved per email / 300 hours saved per month
- 1 human action triggers the entire production chain

## Status
Internal tool — actively used in production across all agency 
email clients.
