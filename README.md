# Muhammad Dawood | DevOps Portfolio

[Live portfolio](https://idavidkhan.github.io/DevOps/) · [Projects](https://idavidkhan.github.io/DevOps/#projects) · [Contact](https://idavidkhan.github.io/DevOps/#contact) · [Run locally](#run-locally)

Muhammad Dawood is a DevOps engineer based in Islamabad, Pakistan. His portfolio covers AWS infrastructure, deployment automation, containers and monitoring. Three project summaries show how he approached incident detection, container image size and infrastructure provisioning.

[GitHub](https://github.com/idavidkhan) · [LinkedIn](https://www.linkedin.com/in/idavidkhan) · [Book a call](https://calendly.com/idavidkhann/30min)

## Selected projects

| Project                              | Engineering question                                                      | Approach                                                                                                                    |
| ------------------------------------ | ------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Three-tier application on Kubernetes | How can a team spot resource pressure and repeated pod restarts?          | Deploy the application on Kind, install Prometheus and Grafana through Helm and configure eight alerting rules.             |
| Docker image optimization            | How much of the build environment needs to ship with the application?     | Separate build and runtime stages and use smaller base images. The project reports a reduction from 1.1 GB to about 160 MB. |
| AWS infrastructure automation        | How can the team reproduce an environment without repeating manual setup? | Define networking, compute, load balancing and access roles in Terraform modules with shared state.                         |

The cards describe the work and list the tools used. The [portfolio repository](https://github.com/idavidkhan/DevOps) contains the website source. The three project records currently have no public code or demo links.

## Explore the portfolio

The opening panel presents Dawood's role, location and availability in a YAML-style profile card. Use **view projects** to go straight to the work or **say hello** to reach the contact form. The navigation also links to the professional summary, skill groups, experience and education.

```mermaid
flowchart TD
    A["Profile"] -->|View projects| B["Review project cards"]
    A -->|Say hello| C["Contact section"]
    B --> D["Review skills and experience"]
    D --> C
    C --> E["Send an inquiry"]
    C --> F["Book a call"]
```

## Run locally

Use Node.js 22.12 or later with npm. The Pages workflow uses Node.js 22. If you downloaded the source archive, extract it and start with `npm ci` in the directory containing `package.json`.

```bash
git clone https://github.com/idavidkhan/DevOps.git
cd DevOps
npm ci
npm run dev
```

Open the URL Vite prints, normally [localhost:5173/DevOps/](http://localhost:5173/DevOps/). Keep the capital D and O. You can browse the site without a database, local API or environment file.

| Command           | Purpose                                                               |
| ----------------- | --------------------------------------------------------------------- |
| `npm run dev`     | Start the development server.                                         |
| `npm run lint`    | Run Oxlint across the project.                                        |
| `npm run build`   | Run the TypeScript build checks and write the static site to `dist/`. |
| `npm run preview` | Serve the latest build locally.                                       |

## Maintain the site

React renders one page from a typed [profile](src/data/portfolio.ts) and a [navigation list](src/data/nav.ts). Tailwind CSS and [global styles](src/styles/globals.css) define the layout, grid and typography. The `portfolio.yaml` label is a design detail. The content lives in TypeScript.

### Edit the profile

Change the relevant field in `PROFILE`, then check every section that uses it. For example, editing the email address changes both the opening card and the contact details. The Formspree recipient is configured separately.

```mermaid
flowchart TD
    A["Edit profile data"] --> B{"Which fields changed?"}
    B -->|Identity| C["Review hero and contact"]
    B -->|Projects| D["Review cards and links"]
    B -->|Career| E["Review experience and education"]
    C --> F["Check types and preview"]
    D --> F
    E --> F
```

See [Content management](docs/CONTENT_MANAGEMENT.md) for the field map, project link rules and details that also appear outside the profile.

### Contact form

The form posts a name, email address and message to Formspree. A successful response clears the fields. A failed submission leaves the draft available for another attempt.

```mermaid
flowchart TD
    A["Submit inquiry"] --> B{"Fields valid?"}
    B -->|No| C["Correct input"]
    C --> A
    B -->|Yes| D["Send to Formspree"]
    D -->|Accepted| E["Clear form and confirm"]
    D -->|Failed| F["Keep draft and show error"]
```

The local build uses the configured endpoint. Follow the [contact test procedure](docs/CONTACT_FORM.md#test-without-sending-email) to exercise both outcomes without sending a message.

### GitHub Pages

The [deployment workflow](.github/workflows/deploy.yml) runs on pushes to `main` and on manual dispatch. GitHub Actions publishes the output of a fresh build, so make changes in the source files.

```mermaid
flowchart TD
    A["Push to main"] --> C["Install locked dependencies"]
    B["Manual run"] --> C
    C --> D{"Lint and build pass?"}
    D -->|No| E["Review the failed step"]
    D -->|Yes| F["Upload dist"]
    F --> G["Deploy to GitHub Pages"]
```

The [deployment guide](docs/DEPLOYMENT.md) covers the `/DevOps/` base path, canonical URL, sitemap and social preview.

## Documentation

| Guide                                            | What it covers                                          |
| ------------------------------------------------ | ------------------------------------------------------- |
| [Architecture](docs/ARCHITECTURE.md)             | Rendering, component responsibilities and browser state |
| [Content management](docs/CONTENT_MANAGEMENT.md) | Profile fields, project actions and navigation          |
| [Contact form](docs/CONTACT_FORM.md)             | Formspree configuration, response handling and testing  |
| [Design system](docs/DESIGN_SYSTEM.md)           | Color, typography, responsive layout and interaction    |
| [Development](docs/DEVELOPMENT.md)               | Local setup, checks and troubleshooting                 |
| [Deployment](docs/DEPLOYMENT.md)                 | GitHub Pages publishing and preview verification        |

[Contributing](CONTRIBUTING.md) · [Support](SUPPORT.md) · [Privacy](PRIVACY.md) · [Security](SECURITY.md)

## License

Copyright 2026 Muhammad Dawood. Distributed under the [MIT License](LICENSE).
