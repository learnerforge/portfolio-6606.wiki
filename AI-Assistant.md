# AI Assistant

The on-site assistant (`src/components/AiAssistant.vue` + `src/ai/*`) is a **deterministic, rule-based chat** — no API calls, no server, no cost. It answers recruiter/visitor questions from your data + a Markdown knowledge base, and can even drive the site (jump to sections, open email, switch theme).

## Where the knowledge comes from

Two sources, merged at query time:

1. **Structured** — [`src/data/portfolio.js`](https://github.com/learnerforge/portfolio-6606/blob/main/src/data/portfolio.js) (`profile`, `projects`, `skills`, …)
2. **Free-form** — [`src/ai/notes.md`](https://github.com/learnerforge/portfolio-6606/blob/main/src/ai/notes.md), a knowledge base you edit in plain Markdown:

```md
## Projects
> aliases: projects, project, builds, work samples, catalogue
1. PathForge AI — AI-guided roadmap generator ...
```

- `## Heading` → section title (used for scoring + the "what notes do you have?" intent)
- `> aliases: a, b, c` → optional keywords used for matching queries to sections
- body lines → the answer text, paraphrased by `ask()`

## How a query is answered

```
query → match intentional intents (goto section / theme / email / link)
       └─ else: score against notes (aliases + heading words) → best-fit section
       └─ else: fallback (available intents)
```

`ask(text)` returns:

```js
{ text, action: { type: 'goto'|'mailto'|'link', ... } | null, intent }
```

- **goto** — scrolls to a section via `scrollToTarget()` (Lenis/native fallback)
- **mailto** — opens the contact email composer
- **link** — opens an external URL (GitHub profile, project repo, LeetCode, …)
- **null action** — plain text answer

Intents are a short slug (`skills`, `projects`, `notes`, `theme`, `fallback`, …) used for logging.

## Built-in intents

| Intent | Triggers on | Action |
| --- | --- | --- |
| section nav | `show`, `go to`, `take me to`, `open`, `see` + section word | `goto` |
| theme | `theme`, `dark/light`, `nebula/paper`, `switch` | `setTheme` |
| contact | `email`, `reach`, `hire`, `get in touch` | `mailto` / links |
| notes list | "what notes do you have?" | lists section titles |
| fallback | everything else unmatched | generic guidance |

## Logging

Every interaction is written to `localStorage['portfolio-ai.logs']` (capped at 300 entries) and, in dev, `console.debug` with intent + query + action. Best-effort — storage failures are swallowed.

## Editing the assistant (recipes)

- **Teach a new fact** → add/edit a section in `notes.md`. No code change. Example: a new certification → add `## Certifications` bullet.
- **Rename phrasing** → update the `> aliases:` line for that section.
- **Add a huge feature/gap** → match keywords poorly? Add an alias.
- **Change theme labels** → `THEME_LABELS` in `assistant.js`.

## UI notes

- FAB bottom-right (12px/mobile) with sparkles icon; opens a panel above it.
- Suggestion chips render as quick questions/turns.
- Panel restores focus to the trigger on close; `aria-label`s on icon-only controls.
- Theming of bubbles/avatar uses `--btn-fill` (verified contrast — see [[Accessibility]]).

## Performance

The assistant is lazy-loaded via `defineAsyncComponent` and its knowledge base is a tiny raw-imported `.md` — no impact on first paint. Logging is synchronous but trivial and localStorage-capped.