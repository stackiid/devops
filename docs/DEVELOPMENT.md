# Development

## Prepare a local copy

Use Node.js 22.12 or later with npm. Run the following commands in the directory containing [package.json](../package.json) and [package-lock.json](../package-lock.json).

```bash
npm ci
npm run dev
```

Open the address printed by Vite, normally [http://localhost:5173/DevOps/](http://localhost:5173/DevOps/). The base path applies during development as well as after deployment. No local API or database setup is required.

The contact form points to the configured Formspree endpoint even on localhost. Use [intercepted requests](CONTACT_FORM.md#test-without-sending-email) for submission checks.

## Change a section

1. Check whether the change belongs in [profile data](../src/data/portfolio.ts) or the component that presents it.
2. For a new profile field, update [types.ts](../src/data/types.ts), supply the value in `PROFILE` and render it in the appropriate component.
3. For a new section, use [Section](../src/components/Section.tsx) and mount the component in [App](../src/App.tsx). Assign a unique section ID.
4. Add the matching fragment to [nav.ts](../src/data/nav.ts). Check both header layouts.

The [Tailwind configuration](../tailwind.config.js) scans the root HTML and source files. Use complete utility class names in the source so the production build can detect them.

## Run the checks

```bash
npm run lint
npm run build
npm run preview
```

Oxlint checks the source according to [.oxlintrc.json](../.oxlintrc.json). The build runs `tsc -b` before Vite bundles the site. Preview serves the last build. Repeat the build after editing a file.

There is no automated test script in the package. Use the following checks against the preview server.

## Browser checklist

| Area                | Check                                                                                                           |
| ------------------- | --------------------------------------------------------------------------------------------------------------- |
| Profile             | Confirm that the name, role and status match the intended record and that long fields fit within the card.      |
| Desktop navigation  | Follow all six links. The name in the header should return to the top.                                          |
| Mobile navigation   | Open the drawer, check background scroll locking and close it with Escape. Repeat by selecting a section.       |
| Breakpoints         | Compare a phone width with 740 px and 1024 px. At 740 px, expect a two-column project grid and the mobile menu. |
| Project actions     | Compare each card with its URL fields. A missing destination should leave no empty action.                      |
| Contact             | Test required fields, invalid email, a failed request, a successful response and temporary feedback.            |
| Keyboard and motion | Check focus outlines. Turn on reduced motion and follow an anchor again.                                        |
| Sharing             | Inspect the page source and open the image declared in the sharing tags.                                        |

## Troubleshooting

**Assets return 404.** Check the exact case of `/DevOps/`. Serve the site over HTTP through Vite. Opening the built HTML directly from disk does not reproduce the hosting path.

**The preview shows older copy.** Rebuild after editing the source. Check that the browser is using the preview port and the intended project folder.

**An import works locally but fails on Linux.** Match the filename and import capitalization. Both [Vite](../vite.config.ts) and [TypeScript](../tsconfig.app.json) resolve `@/` under `src/`.

[Deployment](DEPLOYMENT.md) · [Contributing](../CONTRIBUTING.md) · [Support](../SUPPORT.md)
