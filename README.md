Intelligent Disease Assessment Questionnaire - Quick Start
-----------------------------------------------
This is an AI-powered disease assessment questionnaire with adaptive question flow using Vue + Vuetify + TensorFlow.js

Files created under /src and package.json.
This is a Vite + Vue 3 + Vuetify 3 project with a simple adaptive questionnaire
that can optionally call OpenAI if you provide an API key at runtime.

How to run locally:
1. unzip or copy files into a folder
2. cd into folder
3. npm install
4. npm run dev
5. Open http://localhost:5173

Notes:
- The OpenAI key is optional; if provided, the app will attempt to call the Chat Completions API.
- The project uses a simple rule-based engine for adaptive questions; you can extend it.
