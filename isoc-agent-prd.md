<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" class="logo" width="120"/>

# Help me create a product requirements document. Here's what we're building:

Our non profit has a complex set of bylaws.
I want to create an n8n workflow.
This work flow should accept a message from telegram
Pass the question to an AI agent that has our bylaws as data or context.
Return the response to the user via telegram.

Here’s a **Product Requirements Document (PRD)** outline for your n8n workflow, tailored to your non-profit's needs and workflow. This PRD will provide clarity for all stakeholders and technical implementers.

**Product Requirements Document (PRD): n8n Bylaws Q\&A Workflow for Telegram**

## 1. Purpose

Build an n8n workflow that:

- Accepts questions from Telegram users.
- Passes the questions to an AI agent with the non-profit’s bylaws as context.
- Returns AI-generated answers back to the originating Telegram user.


## 2. Stakeholders

- **Owners:** Non-profit leadership (you/James Pakele)
- **Users:** Telegram group/channel participants (members, staff, public)
- **Technical Implementer:** n8n admin/dev, AI solution provider


## 3. Background/Context

The non-profit operates under complex bylaws. Members and staff need fast, consistent answers to questions about these bylaws. Current manual answering is slow, inconsistent, and increases the risk of misinterpretation.

## 4. Features \& Requirements

### 4.1 Must-Have (MVP)

- Receive questions from Telegram, triggered by n8n.
- Identify which Telegram user sent the question.
- Pass the question and complete bylaws text to an AI agent (e.g., OpenAI GPT, Claude, Gemini, LLM of your choice).
- AI agent must have direct access (as context or vector search) to the bylaws.
- Return an answer, with appropriate context or citation, to the original Telegram user.
- Handle unknown or ambiguous queries gracefully (e.g., respond “I’m not sure—please rephrase or contact staff”).


### 4.2 Should-Have (Phase 1 enhancements)

- Log all questions and answers (for review/audit).
- Track accuracy or feedback from users (thumbs up/down or simple feedback after each answer).


### 4.3 Nice-To-Have (Future)

- Allow fallback/override to staff if the AI does not know or if users dispute the answer.
- Multi-language support.
- Analytics dashboard for question trends.


## 5. Workflow Overview (Technical Flow)

1. **Trigger:** Telegram message received (via n8n’s Telegram Bot integration).
2. **Parse:** Extract question and user info (chat_id, username).
3. **Context Construction:** Retrieve/attach the bylaws corpus as AI context (plain text, or via vector embeddings/search).
4. **AI Processing:** Send question (plus context) to LLM via HTTP Request node or native integration.
    - If context too large, perform vector similarity search on the question to return only relevant clips.
5. **Respond:** Receive answer from AI, send reply to Telegram user/chat using n8n.
6. **Logging:** Store Q\&A pair in a Google Sheet or database for future review.

## 6. Technical Requirements

- **n8n Hosted Environment:** (cloud or self-hosted)
- **Telegram Bot API:** Bot token and permissions set up.
- **AI Integration:** OpenAI API, Claude API, Gemini Pro API, or custom endpoint with your bylaws embedded/contextualized.
- **Bylaws Storage:** File, database, or knowledge base accessible to n8n or AI.
- **Logging:** Google Sheet, Airtable, or DB (optional in MVP).


## 7. Success Criteria

- 90% of bylaw questions sent to Telegram bot receive an AI answer in 1 minute or less.
- Feedback system shows ≥80% user satisfaction.
- No unauthorized access/leakage of bylaws or sensitive data.


## 8. Open Questions

- Where does the bylaws file/text currently live?
- AI integration already in use, or need to decide on a provider?
- Should all Telegram users have access, or only specific group(s)?
- Who will monitor feedback/accuracy?


## Example Workflow (n8n Pseudocode)

```yaml
// High-level pseudo-n8n steps
Telegram Trigger (new message received)
    ->
Function Node (extract question, user)
    ->
AI Agent Node (send question and bylaws/context)
    ->
Function Node (receive/process answer, format reply)
    ->
Telegram Node (send message to user)
    ->
Google Sheets Node (log question & answer)
```

Would you like a sample n8n workflow diagram, or code snippets for specific AI integrations? Let me know if you want this formatted for a proposal or grant application as well!

