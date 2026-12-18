# ✍️ English Grammar Tutor (AI 영문법과 에세이 튜터)

Choose an English writing sample, a writing style and an explanation level to request grammar feedback in Korean.

<img src="docs/screenshots/app.png" width="860" alt="A built-in sample essay in the editor with the beginner explanation level selected, before submission.">

*A built-in sample essay in the editor with the beginner explanation level selected, before submission.*

## ✨ Features

* Load a sample or type a draft and check its word and character counts.
* Choose from four writing contexts and three explanation levels.
* With a working Gemini connection, review corrections, listen to the revised text and revisit up to ten recent results.

## 🛠️ Built With

JavaScript, Tailwind CSS, the Gemini API, Web Speech API and localStorage.

## How it works

The prompt includes the writing context and explanation level. The interface turns a structured model response into a corrected passage, individual explanations and suggestions for more natural phrasing.

## Try it

Click the second example under the editor and select **기초** (Beginner). The word count updates before you send a request.

Live feedback requires a valid Gemini API key and access to the configured model. Analysis sends the draft to Google. The browser stores a saved key and recent results locally. Use sample text, avoid shared devices and never commit a key.

## Run locally

From the repository folder, start a local web server with Python 3.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) with an internet connection to load the external libraries.
