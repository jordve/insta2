
# Content Multiplier

One-click deploy to Vercel. This app turns a single *topic* into 55 Instagram-ready post ideas.

## Quick deploy (novice-friendly)

1. Go to https://vercel.com and sign up / log in with GitHub or Google.
2. Create a new project and **Import from Git** OR upload this repository zip.
   - If you upload the zip: in Vercel, choose "New Project" -> "Upload" and select the `content-multiplier.zip` file.
3. In the Vercel project settings add an environment variable:
   - Key: `OPENAI_API_KEY`
   - Value: *your OpenAI API key*
4. Click **Deploy**.
5. Open the deployed URL, paste a topic (e.g. "ChatGPT prompts to help you get content ideas") and click **Generate 55 Posts**.

## Notes
- The app expects an OpenAI API key set as `OPENAI_API_KEY` in Vercel env variables.
- For testing only: do NOT hardcode your API key in files.
- If the LLM fails to return valid JSON, check Vercel function logs for debugging.
