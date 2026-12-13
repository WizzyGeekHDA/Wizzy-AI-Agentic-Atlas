# Front-end languages and frameworks

The front end is the **presentation layer**: what users see and touch. For AI applications it has a few extra jobs compared with a normal app:

- **Stream** answers token by token so the app feels fast.
- **Show its work**: sources, tool calls, reasoning steps, progress of long tasks.
- **Ask for approval** before the AI takes an action that can't be undone.
- **Handle many inputs**: text, voice, images, files.

## Languages

| Language | Where it runs | Advantages for AI apps | Limits | Choose it when |
|----------|---------------|------------------------|--------|----------------|
| **TypeScript** | Browser, Node.js, edge, mobile (React Native) | The default language of the web. Type safety catches errors early. Best ecosystem of AI UI kits (Vercel AI SDK, CopilotKit, assistant-ui). Same language front and back. | Needs a build step; types add some learning curve | Almost any web AI product. **Recommended default.** |
| **JavaScript** | Browser, Node.js | No build step, easiest to start, runs everywhere | No types, so bugs appear later in larger projects | Quick prototypes, small widgets |
| **Python** (Streamlit, Gradio, Chainlit, Reflex) | Server renders the UI | Build a demo UI in a few lines, in the same language as the AI code. Gradio powers most Hugging Face demos. | Limited design control, scales poorly for many users, not a real product UI | Internal tools, demos, data-science prototypes, class projects |
| **Swift** (SwiftUI) | iPhone, iPad, Mac | Native performance, on-device AI (Apple Foundation Models, Core ML), voice and camera access | Apple platforms only | iOS-first products, on-device or privacy-sensitive AI |
| **Kotlin** (Jetpack Compose) | Android | Native performance, on-device AI (Gemini Nano / ML Kit, LiteRT) | Android only (Kotlin Multiplatform helps share logic) | Android-first products |
| **Dart** (Flutter) | iOS, Android, web, desktop from one codebase | One codebase for every platform, good performance | Smaller AI library ecosystem than TypeScript | Cross-platform mobile apps with a small team |
| **HTML + CSS** | Browser | Universal, accessible, no tooling | Not a programming language: needs JS/TS for interactivity | Static pages, documentation, embedding a chat widget |

## Frameworks

| Framework | Language | Strengths for AI | Watch out for |
|-----------|----------|------------------|---------------|
| **React / Next.js** | TypeScript | Largest ecosystem; server components and streaming built in; most AI UI kits target React first | Many concepts to learn |
| **Vue / Nuxt** | TypeScript | Gentle learning curve, clean templates | Fewer AI-specific components |
| **Svelte / SvelteKit** | TypeScript | Very light and fast, simple reactivity | Smaller community |
| **Angular** | TypeScript | Structured, popular in large enterprises | Heavier, slower to prototype |
| **React Native / Expo** | TypeScript | Mobile apps with web skills | Native features sometimes need extra work |

## AI-specific front-end building blocks

| Building block | What it does | Examples |
|----------------|--------------|----------|
| AI UI SDK | Streaming chat, tool-call rendering, state sync with the backend | Vercel AI SDK, CopilotKit, assistant-ui |
| Generative UI | The model chooses which UI component to show (a chart, a form, a card) instead of only text | Vercel AI SDK UI, MCP Apps, AG-UI |
| Voice | Real-time speech in and out | WebRTC with realtime speech APIs |
| Embeddable chat widget | Drop-in assistant on an existing site | Most AI vendors provide one |

## Rating summary

| Need | TypeScript/React | Python UI | Swift / Kotlin | Flutter |
|------|:---:|:---:|:---:|:---:|
| Fast prototype | ★★ | ★★★ | ★ | ★★ |
| Production web app | ★★★ | ★ | — | ★★ |
| Mobile app | ★★ (React Native) | — | ★★★ | ★★★ |
| On-device AI | ★ | — | ★★★ | ★★ |
| Streaming chat and generative UI | ★★★ | ★★ | ★★ | ★★ |

---
_Last reviewed: 13 December 2026. Contributions welcome: add a framework, update a rating, or link an example in a topic folder._
