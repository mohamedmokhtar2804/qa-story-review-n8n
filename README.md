# AI Story Review & Test Case Generator (n8n)

An n8n workflow that reviews a Jira user story **before** test design, asks about
the gaps it finds, saves the answers on the story, and then generates test cases
with a coverage check, exported to Google Sheets.

<!-- TODO: add a screenshot of the workflow canvas, for example docs/workflow.png -->
<!-- TODO: add the demo video link here -->

## Why this exists

Most test cases are written from stories that are incomplete. Testers then either
guess or go back and forth with the BA for days, and the answers get lost in chat.

This workflow flips the order: **review first, then design tests.**

- The AI asks about missing edge cases, boundaries, roles, and errors.
- You answer in a simple form. You can say "I don't know" or add your own questions.
- Questions and answers are saved as a comment on the Jira story, so the whole team sees them.
- Test cases are built only from answered questions. Anything unanswered becomes an assumption, never a guess.
- Every test case is mapped to a requirement or question ID, and a script checks coverage.

## How it works

```mermaid
flowchart TD
    A[Form: enter Jira story key] --> B{Valid key format?}
    B -- no --> X[Story not found page]
    B -- yes --> C[Jira: get issue]
    C --> D{Story returned?}
    D -- no --> X
    D -- yes --> E[AI review: requirements + questions]
    E --> F[Form: answer the questions]
    F --> G[Merge answers: answered / open / unanswered]
    G --> H[Jira: add comment with Q&A and open questions]
    H --> I[AI: generate test cases]
    I --> J[Coverage check]
    J --> K[Build rows]
    K --> L[Google Sheets: create spreadsheet and append rows]
    L --> M[Form ending page]
```

### Answer options in the form

| What you type | What happens |
|---|---|
| An answer | The question is used to generate test cases |
| `?` (or "I don't know") | Saved as an **Open Question** in the Jira comment. No test cases are built on it |
| Nothing (blank) | Treated as unanswered and listed in the assumptions |
| Extra question boxes | Your own questions, treated like the AI's questions (with IDs) |

### Output

A Google Sheet named `Test Cases - <STORY-KEY> - <date>` with a tab named after the story,
and these columns:

`Test ID` | `Title` | `Description` | `Precondition` | `Steps` | `Expected Result`

The sheet can be reviewed, edited, and imported into your test management tool.

## Why a workflow and not an AI agent

The steps are known in advance: fetch the story, review, ask, generate, check, export.
An agent decides its own steps, which means higher cost, slower runs, and less predictable results.
Here the AI is used only where language understanding is needed. Everything else is fixed logic
(validation, merging answers, the coverage check), so the process stays trustworthy for a team.

## Requirements

- n8n (tested on **2.47.7**, self-hosted)
- A Jira Cloud site and an Atlassian API token
- A Google Gemini API key (or any chat model supported by n8n)
- A Google account for Google Sheets (OAuth client)

## Quick start

### 1. Run n8n locally

Official docs: <https://docs.n8n.io/hosting/>

With Docker:

```bash
docker run -it --rm --name n8n -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```

Then open <http://localhost:5678>.

Video walkthrough (third party): <https://www.youtube.com/watch?v=QqKdGHgvvOI>

### 2. Import the workflow

1. In n8n: **Workflows > Import from File**.
2. Select the workflow JSON file from this repo.

### 3. Create your credentials

| Credential | Where to get it |
|---|---|
| Google Gemini API key | <https://aistudio.google.com/api-keys> |
| Jira API token | <https://id.atlassian.com/manage-profile/security/api-tokens> |
| Google OAuth client | <https://console.cloud.google.com/auth/clients/create> |

**Jira Software Cloud API**
- Email: your Atlassian account email
- API token: the token you created
- Domain: `https://your-site.atlassian.net`
# AI Story Review & Test Case Generator (n8n)

An n8n workflow that reviews a Jira user story **before** test design, asks about
the gaps it finds, saves the answers on the story, and then generates test cases
with a coverage check, exported to Google Sheets.

<!-- TODO: add a screenshot of the workflow canvas, for example docs/workflow.png -->
<!-- TODO: add the demo video link here -->

## Why this exists

Most test cases are written from stories that are incomplete. Testers then either
guess or go back and forth with the BA for days, and the answers get lost in chat.

This workflow flips the order: **review first, then design tests.**

- The AI asks about missing edge cases, boundaries, roles, and errors.
- You answer in a simple form. You can say "I don't know" or add your own questions.
- Questions and answers are saved as a comment on the Jira story, so the whole team sees them.
- Test cases are built only from answered questions. Anything unanswered becomes an assumption, never a guess.
- Every test case is mapped to a requirement or question ID, and a script checks coverage.

## How it works

```mermaid
flowchart TD
    A[Form: enter Jira story key] --> B{Valid key format?}
    B -- no --> X[Story not found page]
    B -- yes --> C[Jira: get issue]
    C --> D{Story returned?}
    D -- no --> X
    D -- yes --> E[AI review: requirements + questions]
    E --> F[Form: answer the questions]
    F --> G[Merge answers: answered / open / unanswered]
    G --> H[Jira: add comment with Q&A and open questions]
    H --> I[AI: generate test cases]
    I --> J[Coverage check]
    J --> K[Build rows]
    K --> L[Google Sheets: create spreadsheet and append rows]
    L --> M[Form ending page]
```

### Answer options in the form

| What you type | What happens |
|---|---|
| An answer | The question is used to generate test cases |
| `?` (or "I don't know") | Saved as an **Open Question** in the Jira comment. No test cases are built on it |
| Nothing (blank) | Treated as unanswered and listed in the assumptions |
| Extra question boxes | Your own questions, treated like the AI's questions (with IDs) |

### Output

A Google Sheet named `Test Cases - <STORY-KEY> - <date>` with a tab named after the story,
and these columns:

`Test ID` | `Title` | `Description` | `Precondition` | `Steps` | `Expected Result`

The sheet can be reviewed, edited, and imported into your test management tool.

## Why a workflow and not an AI agent

The steps are known in advance: fetch the story, review, ask, generate, check, export.
An agent decides its own steps, which means higher cost, slower runs, and less predictable results.
Here the AI is used only where language understanding is needed. Everything else is fixed logic
(validation, merging answers, the coverage check), so the process stays trustworthy for a team.

## Requirements

- n8n (tested on **2.47.7**, self-hosted)
- A Jira Cloud site and an Atlassian API token
- A Google Gemini API key (or any chat model supported by n8n)
- A Google account for Google Sheets (OAuth client)

## Quick start

### 1. Run n8n locally

Official docs: <https://docs.n8n.io/hosting/>

With Docker:

```bash
docker run -it --rm --name n8n -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```

Then open <http://localhost:5678>.

Video walkthrough (third party): <https://www.youtube.com/watch?v=QqKdGHgvvOI>

### 2. Import the workflow

1. In n8n: **Workflows > Import from File**.
2. Select the workflow JSON file from this repo.

### 3. Create your credentials

| Credential | Where to get it |
|---|---|
| Google Gemini API key | <https://aistudio.google.com/api-keys> |
| Jira API token | <https://id.atlassian.com/manage-profile/security/api-tokens> |
| Google OAuth client | <https://console.cloud.google.com/auth/clients/create> |

**Jira Software Cloud API**
- Email: your Atlassian account email
- API token: the token you created
- Domain: `https://your-site.atlassian.net`

[Recording 2026-12-07 145105.zip](https://github.com/user-attachments/files/35981624/Recording.2026-12-07.145105.zip)


**Google Gemini API**
- Paste the API key from AI Studio.
[Recording 2026-12-07 145112.zip](https://github.com/user-attachments/files/35981638/Recording.2026-12-07.145112.zip)

**Google Sheets OAuth2 API**
1. In Google Cloud, enable the **Google Sheets API** and the **Google Drive API**.
2. Configure the OAuth consent screen and add your own email as a test user.
3. Create an OAuth client of type **Web application**.
4. Copy the **OAuth Redirect URL** from the credential screen in n8n and add it to the
   client's **Authorized redirect URIs**. On a local install it usually looks like
   `http://localhost:5678/rest/oauth2-credential/callback`.
5. Paste the Client ID and Client Secret into n8n and connect your account.
[Recording 2026-12-07 145353.zip](https://github.com/user-attachments/files/35981649/Recording.2026-12-07.145353.zip)

### 4. Attach credentials to the nodes

Open every node that shows a warning (Jira, the two Gemini model nodes, the two Google Sheets nodes)
and select your credentials.

### 5. Run it

1. Open the **On form submission** node and copy the **Test URL**.
2. Click **Execute workflow**, open the Test URL, and enter a story key such as `ABC-123`.
3. Wait for the questions page (10 to 30 seconds), answer, and submit.
4. When it works, activate the workflow and use the **Production URL**.

## Customizing

| What | Where |
|---|---|
| Use another AI model | Replace the Gemini Chat Model nodes with any n8n chat model node |
| Number and type of questions | The system message of the first **Basic LLM Chain** |
| Test case style and coverage rules | The system message of the second **Basic LLM Chain** |
| Extra question slots in the form | The Code nodes that build the form fields and merge the answers |
| Output columns | The **Build Excel Rows** Code node |

## Known issues and troubleshooting

**The questions page never appears (the page keeps loading)**
- With the **free ngrok plan**, ngrok injects a warning page (`ERR_NGROK_6024`) that blocks the
  form's status polling. Use a paid ngrok plan, Cloudflare Tunnel, or another way to expose n8n.
- Check that `WEBHOOK_URL` in your n8n environment matches how you open the form.
- Make sure **Save execution progress** is enabled in the workflow settings.

**`Model output doesn't fit required format`**
- The model returned invalid or cut-off JSON. Increase the maximum output tokens, ask for fewer
  questions, or use a more capable model. Small models often fail at structured output.

**The AI asks shallow or generic questions**
- The story is probably too thin (empty description). Add details and acceptance criteria.
  Tune the review prompt for your domain.

**Waiting executions pile up**
- If someone closes the questions page, the execution stays in `Waiting`. Enable **Limit Wait Time**
  on the form node that shows the questions, and clean up old executions.

**Google Sheets credential stops working after a few days**
- If your Google OAuth app is in "Testing" mode, tokens can expire quickly. Reconnect the
  credential, or publish the OAuth app.

**The Jira description looks like JSON**
- Jira Cloud returns rich text in a structured format. The workflow passes it to the model as is;
  you can add a small Code node to convert it to plain text if you want cleaner input.

## Privacy and security

- Story text is sent to the AI provider you choose. Only use stories you are allowed to share,
  and check your provider's data usage terms (free tiers often differ from paid ones).
- The workflow writes a **comment on the Jira story**, which the whole team can see.
- Never commit API keys, tokens, or exported credentials. Exported workflows do not include secrets,
  but they can include names, URLs, and pinned test data, so review before sharing.
- AI output must be **reviewed by a human** before it is used as official test documentation.

## Roadmap ideas

- Import test cases directly into a test management tool through its API
- Generate Playwright scripts from approved test cases
- Generate API tests from OpenAPI specs
- Support more models and providers through one configuration step
- Multi-language stories

Contributions and ideas are welcome. Open an issue or a pull request.

## License

MIT. See the `LICENSE` file. Note that n8n itself has its own license; check its terms
before using it commercially.

**Google Gemini API**
- Paste the API key from AI Studio.

**Google Sheets OAuth2 API**
1. In Google Cloud, enable the **Google Sheets API** and the **Google Drive API**.
2. Configure the OAuth consent screen and add your own email as a test user.
3. Create an OAuth client of type **Web application**.
4. Copy the **OAuth Redirect URL** from the credential screen in n8n and add it to the
   client's **Authorized redirect URIs**. On a local install it usually looks like
   `http://localhost:5678/rest/oauth2-credential/callback`.
5. Paste the Client ID and Client Secret into n8n and connect your account.

### 4. Attach credentials to the nodes

Open every node that shows a warning (Jira, the two Gemini model nodes, the two Google Sheets nodes)
and select your credentials.

### 5. Run it

1. Open the **On form submission** node and copy the **Test URL**.
2. Click **Execute workflow**, open the Test URL, and enter a story key such as `ABC-123`.
3. Wait for the questions page (10 to 30 seconds), answer, and submit.
4. When it works, activate the workflow and use the **Production URL**.

## Customizing

| What | Where |
|---|---|
| Use another AI model | Replace the Gemini Chat Model nodes with any n8n chat model node |
| Number and type of questions | The system message of the first **Basic LLM Chain** |
| Test case style and coverage rules | The system message of the second **Basic LLM Chain** |
| Extra question slots in the form | The Code nodes that build the form fields and merge the answers |
| Output columns | The **Build Excel Rows** Code node |

## Known issues and troubleshooting

**The questions page never appears (the page keeps loading)**
- With the **free ngrok plan**, ngrok injects a warning page (`ERR_NGROK_6024`) that blocks the
  form's status polling. Use a paid ngrok plan, Cloudflare Tunnel, or another way to expose n8n.
- Check that `WEBHOOK_URL` in your n8n environment matches how you open the form.
- Make sure **Save execution progress** is enabled in the workflow settings.

**`Model output doesn't fit required format`**
- The model returned invalid or cut-off JSON. Increase the maximum output tokens, ask for fewer
  questions, or use a more capable model. Small models often fail at structured output.

**The AI asks shallow or generic questions**
- The story is probably too thin (empty description). Add details and acceptance criteria.
  Tune the review prompt for your domain.

**Waiting executions pile up**
- If someone closes the questions page, the execution stays in `Waiting`. Enable **Limit Wait Time**
  on the form node that shows the questions, and clean up old executions.

**Google Sheets credential stops working after a few days**
- If your Google OAuth app is in "Testing" mode, tokens can expire quickly. Reconnect the
  credential, or publish the OAuth app.

**The Jira description looks like JSON**
- Jira Cloud returns rich text in a structured format. The workflow passes it to the model as is;
  you can add a small Code node to convert it to plain text if you want cleaner input.

## Privacy and security

- Story text is sent to the AI provider you choose. Only use stories you are allowed to share,
  and check your provider's data usage terms (free tiers often differ from paid ones).
- The workflow writes a **comment on the Jira story**, which the whole team can see.
- Never commit API keys, tokens, or exported credentials. Exported workflows do not include secrets,
  but they can include names, URLs, and pinned test data, so review before sharing.
- AI output must be **reviewed by a human** before it is used as official test documentation.

## Roadmap ideas

- Import test cases directly into a test management tool through its API
- Generate Playwright scripts from approved test cases
- Generate API tests from OpenAPI specs
- Support more models and providers through one configuration step
- Multi-language stories

Contributions and ideas are welcome. Open an issue or a pull request.

## License

MIT. See the `LICENSE` file. Note that n8n itself has its own license; check its terms
before using it commercially.
