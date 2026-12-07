# Codemaster Build Prompt

Build a production-quality, private-first, mobile-friendly coding assistant named **Codemaster**.

## Goal
Create a polished web app that can feel like an intelligent coding workspace and is designed for future integration with an AI provider, cloud backend, GitHub, voice, and permitted phone automation.

## Non-negotiable safety and permissions
- Never claim that the app can control a phone, open apps, change settings, inspect settings, execute code, access repositories, or use a cloud AI unless real integrations and permissions are implemented.
- Never request or store passwords, API keys, private keys, tokens, or secrets in chat/local storage.
- Use provider credentials only in a secure backend, never in browser JavaScript.
- The app must not silently perform device or account actions.
- Every external action, repository write, settings change, or app-opening action requires explicit user authorization.
- Code is untrusted. Never execute pasted code in the browser or automatically execute model-generated commands.
- Clearly distinguish implemented features from planned integrations.

## Technology
- Framework: Vite + vanilla JavaScript if no framework is requested.
- JavaScript and Python support.
- Responsive, installable PWA.
- Mobile-first layout.
- Local-only prototype behavior with no backend.
- Persistent local storage for chat, queue, and preferences.
- Service worker for a cached app shell and offline repeat visits.
- No external runtime AI dependency unless the user explicitly supplies provider configuration.

## Visual direction
Create a sophisticated dark workspace inspired by a modern desktop coding assistant:
- Deep navy/charcoal background.
- Left sidebar with brand, Assistant, Code Review, Task Queue, Settings, local status, and profile area.
- Top header with workspace breadcrumb and idle status.
- Large welcome state with a central prompt box.
- Clean typography, restrained lavender accents, green status indicators, subtle borders and shadows.
- Clear empty states and a task queue.
- Responsive mobile layout.
- Polished idle screen after configurable inactivity.

## Core screens
### Assistant
- Conversation view.
- Saved message history.
- Text composer.
- Suggestion cards.
- Voice-input button where supported by the browser.
- Optional text-to-speech for assistant replies.
- Explicit notice that a local prototype is not connected to an AI model.
- Do not silently send user text to an external service.

### Code Review
- Paste JavaScript or Python.
- Detect JavaScript/Python automatically or allow selection.
- Perform only transparent, documented, local static text checks.
- Check for:
  - Dynamic execution patterns such as `eval` or `new Function`.
  - Possible hard-coded credentials.
  - TODO/FIXME markers.
  - JavaScript console logging.
  - Python bare `except` clauses.
  - Plain HTTP URLs.
  - Simple mismatched delimiter counts.
- Clearly state that checks are not compilation, test execution, security auditing, or proof of correctness.
- Never execute pasted code.

### Task Queue
- Add and remove queue items.
- Persist items locally.
- Items are a checklist only.
- Do not imply autonomous task execution.

### Settings
- Two-minute idle toggle.
- Assistant voice reply toggle.
- Clear local workspace data control with confirmation.
- Explicit status that AI/cloud connection, phone automation, settings scanning, and app control are unavailable unless separately configured and authorized.

### Idle mode
- Enter idle after two minutes of no pointer or keyboard activity when enabled.
- Show a calm ready screen.
- Preserve state.
- Provide a wake button.
- Allow the idle setting to be disabled.

## Voice behavior
- Voice input should use browser APIs where supported.
- Voice output should use browser speech synthesis where supported.
- Search installed voices for a female-sounding name, but never guarantee a specific voice or accent.
- Keep voice replies concise and fast when enabled.
- Handle unsupported APIs gracefully.

## Future integrations
The implementation may provide adapters/interfaces for, but must not falsely connect:
- GitHub repository inspection and pull requests.
- Domain, gateway, DNS, website, and app metadata research.
- Secure cloud AI provider integration.
- Mobile app or OS automation via an explicitly authorized native app.
- Permission management and settings inspection.
- User-controlled memory that is transparent and deletable.
- GitHub Actions and build/test validation.
- Queue workers and parallel task windows.
- Online/offline model fallback.

## Memory and learning
- Prototype memory is limited to browser-local chat and tasks.
- Do not claim model training or learning.
- Any future memory feature must show what is remembered and let the user inspect/delete it.
- Never silently learn from other users or across private accounts.

## App behavior
- Keep the interface fast and responsive.
- Avoid external fonts or network dependencies unless the app package includes safe fallbacks.
- Include a README documenting setup and actual limitations.
- Include `.gitignore`, PWA manifest, and service worker.
- Include package scripts for development, build, and preview.
- Build successfully with Node.js 18+.
- Do not ship placeholder secrets or fake API integrations.
- Make basic checks accessible and understandable.

## Local stub behavior
Use simple local replies for prompts containing:
- Code review requests.
- Task/queue requests.
- Phone/app/settings requests.
- GitHub/website/app/domain/gateway requests.
- Memory/learning requests.

For unsupported actions, state the limitation briefly and direct the user toward a safe next step. Do not invent capabilities.

## README
Document:
- Installation and commands.
- Implemented features.
- Explicit limitations.
- Privacy and security model.
- Voice-browser variability.
- Offline shell behavior.
- Safe next steps for adding a real AI backend and native mobile automation.

## Delivery
- Create all source files in the repository.
- Commit them to the repository's default branch.
- Do not include secrets.
- Verify the production build succeeds.
- Summarize completed files and important limitations in the final response.
