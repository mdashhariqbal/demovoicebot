# Ashhar Voice Bot

Tap a button, ask a question out loud, and hear the answer. Visitors need no account, no install, and no API key.

**Live Demo:** [demovoicebot.vercel.app](https://demovoicebot.vercel.app/)

## Deploy in About 5 Minutes (Free)

1. **Get a free AI key.** Sign up at [console.groq.com](https://console.groq.com) (no card needed), open **API Keys**, and create a key.
2. **Push to GitHub.** Fork this repo or upload the folder to a new GitHub repository.
3. **Deploy on Vercel.** At [vercel.com](https://vercel.com), choose **Add New > Project**, import the repository, and add this Environment Variable:
   - **Name:** `GROQ_API_KEY`
   - **Value:** the key from step 1
   
   Click **Deploy**.
4. **Test it.** Open your Vercel URL in Chrome on desktop or mobile and tap any example question.

*No GitHub?* Run `npx vercel --prod` inside this folder, then run `npx vercel env add GROQ_API_KEY production` and redeploy.

## Customize the Persona

Edit [`lib/persona.js`](lib/persona.js) (the lines marked `EDIT`), commit your changes, and Vercel will redeploy automatically.

## Tech Stack & Notes

- **How it works:** Uses the browser's Web Speech API for voice input/output and a Vercel serverless function (`api/chat.js`) to query Groq (`llama-3.3-70b-versatile`) without exposing your API key.
- **Browser support:** Voice input works in Chrome, Edge, and Safari. Firefox users can still use the preset question buttons and text box; answers are always spoken aloud.
- **Custom models:** Set the `MODEL` environment variable in Vercel to switch to another Groq-supported model.