# Damco-Ai-Ide
Damco AI — Intelligent Coding Assistant (formal, matches the manifest) 

Here is the practical guide to run and use the extension.

Where to run it
Damco AI is a VS Code extension that targets the VS Code extension host. It also works in any IDE built on the same engine — Cursor, VS Code Insiders, VSCodium. You do not install it like a regular app; you launch it from inside the editor.

Two ways to run it:

Mode	When to use	What it gives you
Dev (F5)
Day-to-day development
Live reload of code, sourcemaps, breakpoints
Packaged (.vsix)
Share with teammates / install permanently
A single file users can install in any VS Code

Step 1 — One-time setup (build the project)
Open a terminal in the project folder and run:

cd D:\DamcoProject\damco-ai-ide
npm install
npm run package
What you should see:

> tsc -p ./
> node ./scripts/build-webview.js
  dist\webview\main.js   8.3kb
[damco-ai] webview build complete → D:\DamcoProject\damco-ai-ide\dist\webview
If those finish without errors, the extension is built and ready.

If npm is not found, your PATH is missing Node. Use: $env:Path = "C:\Users\Pradeep Kumar\AppData\Roaming\nvm\v22.0.0;" + $env:Path in the same PowerShell session before running npm.

Step 2 — Run it (Dev mode, F5)
This is the fastest way and what you'll use 99% of the time.

Open the damco-ai-ide folder in VS Code or Cursor (File → Open Folder…).
Press F5 (or Run → Start Debugging).
A second editor window opens titled [Extension Development Host] — that's where the extension is loaded.
In that new window, click the Damco AI icon in the Activity Bar (left side).
The sidebar chat opens. The first time, you'll see the empty state with example prompts.

If F5 does nothing, open the Run/Debug panel (Ctrl+Shift+D) and pick "Run Extension (Damco AI)" from the dropdown, then click the green play button.

Step 3 — Configure (one minute)
Inside the Extension Development Host window:

Ctrl+Shift+P → Damco AI: Manage API Keys → pick a provider → paste your key.
Skip this entirely if you're using Ollama (local, no key required).
Ctrl+Shift+P → Damco AI: Select Provider/Model → pick provider → pick model.
Default is openai + gpt-4o-mini. Change to ollama + (any installed model) for offline use.
(Optional) Ctrl+Shift+P → Damco AI: Select Assistant → pick general, react, laravel, qa, devops, or documentation.
All of these are persisted to your user settings, so you only do them once.

Step 4 — Use it
A) Free-form chat
Click the Damco AI icon → sidebar opens.
Type a question in the text box.
Ctrl+Enter (or click the send button).
Tokens stream in. While streaming, the Cancel button shows.
On any code block in the answer you get four buttons:
Copy — copies to clipboard
Insert — inserts at the cursor in the active editor
Replace — replaces the editor selection
New file — opens an untitled file with that code
Toggle "Attach selection" at the bottom of the composer to control whether your current editor selection is sent as grounding context.

B) Right-click code actions
Open any file, select the code you want to act on.
Right-click → Damco AI submenu.
Pick one of:
Command	What it does
Explain Code
Plain-English explanation with edge cases
Refactor Code
Idiomatic refactor, behavior preserved
Optimize Performance
Performance-focused rewrite + trade-offs
Fix Bug
Asks for an optional issue description, then fixes
Generate Tests
Asks for an optional framework, then writes tests
Add Documentation
Adds docstrings / JSDoc / PHPDoc as appropriate
Convert Code
Asks for target language, then converts
Generate API Examples
3+ usage examples (curl + client)
Review Security Issues
OWASP-mapped findings with severity
The chat sidebar opens automatically and starts streaming the answer.

C) Keybindings (no menu needed)
Keys	Action
Ctrl+Alt+A
Open Damco AI chat
Ctrl+Alt+E
Explain selected code
Ctrl+Alt+R
Refactor selected code
Ctrl+Enter (in composer)
Send message
On macOS replace Ctrl with Cmd.

D) Header controls in the chat
The leftmost chip (OpenAI · gpt-4o-mini) — click to change provider/model.
The next chip (General / React / …) — click to change assistant persona.
⚿ icon — open the Manage API Keys QuickPick.
➕ icon — start a new chat (clears history for this workspace).
⌫ icon — clear the current conversation.
Step 5 — Daily dev loop
Three terminals (or just two scripts) keep you productive while iterating:

# 1. Watch TypeScript (auto-recompile on save)
npm run watch
# 2. Rebuild webview when you edit the UI
npm run build:webview
# 3. Run tests
npm test
Then Ctrl+Shift+F5 in the Extension Development Host window to reload the extension after changes (or just close that window and press F5 again from the main window).

Step 6 — Share it as a .vsix (optional)
When you want to give it to a teammate or install it permanently:

npm install -g @vscode/vsce
vsce package
Produces damco-ai-ide-0.1.0.vsix. To install in any VS Code:

code --install-extension damco-ai-ide-0.1.0.vsix
Or in the GUI: Extensions panel → "…" menu → Install from VSIX…

Common gotchas
Symptom	Fix
Pressing F5 says "No build task"
Run npm run package once first, or accept VS Code's prompt to install the build task.
Sidebar is blank with "webview UI is not built"
Run npm run build:webview.
"Authentication failed" error in chat
Re-run Damco AI: Manage API Keys, paste a fresh key.
localhost:11434 connection refused (Ollama)
Start the Ollama daemon: ollama serve.
npm not recognized in PowerShell
$env:Path = "C:\Users\Pradeep Kumar\AppData\Roaming\nvm\v22.0.0;" + $env:Path (for this session).
Want to see what was actually sent to the model
View → Output, pick Damco AI channel — every send/stream/error is logged with redaction.
Quickest path from zero to first response
cd D:\DamcoProject\damco-ai-ide
npm install
npm run package
code .            # or: cursor .
→ Press F5 → in the new window, Ctrl+Shift+P → Damco AI: Manage API Keys → paste key → click the Damco AI sidebar icon → type "Hello" → Ctrl+Enter.

That's it.
