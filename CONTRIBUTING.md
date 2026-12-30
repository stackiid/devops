# Contributing

This repository publishes Muhammad Dawood's [DevOps portfolio](https://idavidkhan.github.io/DevOps/). Open a focused pull request for a content correction, accessibility improvement or site defect. For a project inquiry or a role, contact [Dawood directly](https://idavidkhan.github.io/DevOps/#contact).

## Prepare a change

Follow [Run locally](README.md#run-locally) and work on a branch from `main`. Confirm any revisions to employment dates, qualifications, project results or contact information with Dawood before publishing them.

| Change                     | Where to start                                                    | What to verify                                                           |
| -------------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------ |
| Project or profile details | [Profile data](src/data/portfolio.ts)                             | Review all sections that use the changed field.                          |
| New section                | [Page composition](src/App.tsx) and [navigation](src/data/nav.ts) | Check the link target from the desktop header and mobile drawer.         |
| Layout or typography       | [Design system](docs/DESIGN_SYSTEM.md)                            | Check focus, text wrapping and reduced motion.                           |
| Contact form               | [Contact guide](docs/CONTACT_FORM.md)                             | Exercise success and failure with intercepted requests.                  |
| Hosting or metadata        | [Deployment guide](docs/DEPLOYMENT.md)                            | Inspect the built HTML and resolve each asset under the deployment path. |

## Verify the result

```bash
npm ci
npm run lint
npm run build
npm run preview
```

Use the [browser checklist](docs/DEVELOPMENT.md#browser-checklist). Source changes belong in `src/`, `public/` or the root HTML as appropriate. The workflow rebuilds `dist/` on every deployment.

## Submit a pull request

Describe what visitors will see, how to reproduce the previous behavior and which checks passed. Include the viewport width for a layout issue. For profile edits, identify the affected sections and the source of any revised figures.

Exclude credentials, test messages, build caches and installed dependencies. Direct sensitive reports to [Security](SECURITY.md).
