<p align="center"><img src="docs/images/icon.png" width="112" alt="AI Translation app icon"></p>

<h1 align="center">AI Translation</h1>

<p align="center"><strong>Type a sentence, get it back in French, Arabic or Spanish.</strong></p>

<p align="center">Runs in your browser · needs your own AI key</p>

<p align="center"><img src="docs/images/app.jpg" width="380" alt="The PollyGlot translator with a sentence typed in and Arabic chosen"></p>

## Translate in two taps

Type or paste your text, pick French, Arabic or Spanish, and press **Translate**. The answer appears in plain text. Press **Start over** to translate something new.

## Say who you're talking to

Add "to a female" or "to a male" after your sentence and the translation uses the right form. Without it, you get the male form.

## Get started

You need an account with an AI provider (an OpenAI key works). Make a file called `.env` next to `index.html` with three lines:

```
AI_URL=https://api.openai.com/v1
AI_MODEL=<a model name from your provider>
AI_KEY=<your secret key>
```

Then run `npm install` and `npm start`, and open the address it prints. Keep your key private: it is used in the browser, so only run this on your own computer.

Built as a [Scrimba](https://scrimba.com) course project. Scrimba is a coding school: [see their courses](https://scrimba.com/courses).
