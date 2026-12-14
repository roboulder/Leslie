# Leslie

## Leslie – digital assistant

`index.html` is a single-file assistant called Leslie, with a female New Zealand English voice
(uses an `en-NZ` speech voice where the device has one, otherwise the closest English voice),
voice input, and GitHub integration (repos, issues, pull requests, commits, notifications).

Open `index.html` in a browser (Edge on Windows has a built-in en-NZ "Molly" voice), tap ⚙ Settings,
and paste a GitHub personal access token. It is stored only in your browser's localStorage.

### AI brain

Add an Anthropic API key in ⚙ Settings and Leslie answers open-ended questions with Claude
(default model `claude-haiku-5-5`, changeable in Settings). She can also look up your GitHub
repos, issues, pull requests, commits and notifications (read-only) as part of an answer.
The key is stored only in your browser's localStorage and sent only to api.anthropic.com.
Without a key she falls back to simple keyword commands.
