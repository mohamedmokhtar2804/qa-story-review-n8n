<img width="945" height="382" alt="image" src="https://github.com/user-attachments/assets/adfe8414-d7f0-44df-9198-4fe13cd93fd9" /># AI Story Review & Test Case Generator (n8n)

An n8n workflow that reviews a Jira story, asks about missing edge cases,
saves the answers as a Jira comment, and generates test cases with a
coverage check, exported to Google Sheets.

## How it works
1. Enter a Jira story key in the form
2. AI reviews the story and asks questions
3. Answer in a form (type ? if you don't know, or add your own questions)
4. Q&A is saved as a comment on the story
5. Test cases are generated and checked for coverage
6. Result is saved to a Google Sheet
7. <img width="945" height="382" alt="image" src="https://github.com/user-attachments/assets/db208915-9b5b-4965-87aa-de5ac812a322" />
<img width="647" height="322" alt="image" src="https://github.com/user-attachments/assets/3ca35422-fa74-4551-b946-578d1131334c" />
<img width="907" height="256" alt="image" src="https://github.com/user-attachments/assets/5f7dadca-f8a3-49cd-8903-254670447edc" />
<img width="1292" height="271" alt="image" src="https://github.com/user-attachments/assets/492a3a19-73c2-46c4-a0ac-d43daacc1fac" />



## Requirements
- n8n (tested on version 2.47.7, self-hosted)
- Credentials: Jira Software Cloud API, Google Gemini API
  (or any chat model), Google Sheets OAuth2

## Setup
1. In n8n: Workflows > Import from File > select the JSON
2. Open each node that shows a warning and select your credentials
3. Change the model name in the Gemini nodes if needed
4. Run it with the Test URL first, then publish

## Known issues
- With the free ngrok plan, multi-page forms may hang because of
  ERR_NGROK_6024. Use localhost, a paid plan, or Cloudflare Tunnel.
- Small models often return invalid JSON. Use a capable model.

## Notes
AI output must be reviewed by a human before use.

## License
MIT
