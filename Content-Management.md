# Content Management

All content is authored in **one file**: [`src/data/portfolio.js`](https://github.com/learnerforge/portfolio-6606/blob/main/src/data/portfolio.js). Edit it, and every section updates automatically — no HTML, no store, no rebuild of other modules beyond Vite's hot reload.

## File shape

```js
export const portfolio = {
  profile: {
    name, first, last, monogram,
    roles: [...],            // typed in the hero
    tagline,
    location, email,
    linkedin, linkedinHandle,
    github, githubHandle,
    avatar: './images/profile/ganesh-avatar.svg'
  },
  about: { paragraphs, focus, stats },
  experience: [...],
  openTo: [...],
  education: [...],
  projects: [...],           // each with id, num, title, combo, tags, description,
                             // longDescription, problem, solution, features, stack, github
  expertise: [...],          // domain, level, detail, icon
  achievements: [...],
  certifications: [...],
  codingProfiles: [...],     // name, url
  skills: { languages, frontend, backend, devops, ai }
}
```

## Quick recipes

- **Change your name / email / links** → `profile`.
- **Add a project** → append an object to `projects` with `id` (slug), `title`, `subtitle`, `tags`, `description`, optional `longDescription` / `problem` / `solution` for the modal, and `stack`. Keep `flagship: true` on your top project.
- **Add an award** → append to `achievements` (`title`, `org`, `desc`, `tag`).
- **Add a certification** → append to `certifications` (`name`, `issuer`).
- **Grow the skills grid** → add to the `skills.*` arrays.
- **Add a coding profile** → append to `codingProfiles` (`name`, `url`).

## Images

Portfolio assets live in [`public/images/`](https://github.com/learnerforge/portfolio-6606/tree/main/public/images). The avatar referenced by `profile.avatar` is `./images/profile/ganesh-avatar.svg`. Because `base: './'`, paths are relative so the deploy works from any sub-path (GitHub Pages project site, CDN, etc.).

Rule: never use absolute `/images/...` paths — always `./images/...`.

## Icon names

The `expertise[].icon` strings map to a local icon map inside [`src/components/cards/ExpertiseCard.vue`](https://github.com/learnerforge/portfolio-6606/blob/main/src/components/cards/ExpertiseCard.vue) (`bot`, `message`, `brain`, `chip`, `sparkles`). The global icon set for nav/sections/buttons lives in [`src/components/IconSet.vue`](https://github.com/learnerforge/portfolio-6606/blob/main/src/components/IconSet.vue) — same 24×24 / 1.6-stroke conventions. If you add an icon, add its SVG path to the relevant `ICONS` map.

## Assistant knowledge

The on-site AI assistant reads a second, free-form file: [`src/ai/notes.md`](https://github.com/learnerforge/portfolio-6606/blob/main/src/ai/notes.md). It's structured as sections with an optional `> aliases:` line:

```md
## Projects
> aliases: projects, project, builds, work samples
1. PathForge AI — ...
```

Edit/add sections freely — the assistant scores your query against the aliases + heading words and reads back the best match. Full docs in [[AI Assistant]].

## When you edit content

1. Run `npm run smoke` — it regenerates `dist-smoke/` and validates output assumptions.
2. Check your project card in the modal opens and the modal long fields render.
3. If you changed the assistant's answers, ask it in the UI ("show your projects") and confirm the reply uses the new notes.
4. Commit; the GitHub Pages workflow rebuilds automatically (see [[Deployment]]).

## Keeping the repo tidy

- `dist/` and `dist-smoke/` are git-ignored builds (check `.gitignore`).
- `src/data/portfolio.js` is safe to edit any time; don't commit secrets/keys in `public/`.