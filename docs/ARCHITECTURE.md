# Architecture

The portfolio is a single React page. Vite produces static files for GitHub Pages. A visitor can browse the profile without an application server, and the contact form sends inquiries directly to Formspree.

## Rendering the page

[index.html](../index.html) supplies the page metadata, external stylesheets and an empty root element. [main.tsx](../src/main.tsx) loads the global stylesheet and mounts [App](../src/App.tsx) in React Strict Mode.

`App` imports the `PROFILE` object from [portfolio.ts](../src/data/portfolio.ts). It passes that object to the hero and six content sections. The footer receives only the name. The navigation reads its own list from [nav.ts](../src/data/nav.ts).

| Area                                                                            | Responsibility                                                                                   |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| [Hero](../src/components/Hero.tsx)                                              | Renders the name, role, tagline, profile card and two anchor links.                              |
| [About](../src/components/About.tsx) and [Skills](../src/components/Skills.tsx) | Display the summary, competencies and grouped tool names using [Tag](../src/components/Tag.tsx). |
| [Experience](../src/components/Experience.tsx)                                  | Lists the supplied employment records and their bullet points in order.                          |
| [Projects](../src/components/Projects.tsx)                                      | Renders each project summary, technology stack and available links.                              |
| [EducationCerts](../src/components/EducationCerts.tsx)                          | Pairs degree records with a separate list of training and certifications.                        |
| [Contact](../src/components/Contact.tsx)                                        | Displays contact details, external links and the inquiry form.                                   |

[Section](../src/components/Section.tsx) gives each content section its ID, heading and key label. The labels resemble YAML keys. They are rendered text, and the application reads no YAML file.

## Navigation and state

The header links to six IDs in the current document. The name in the header targets `#top`. No router or separate pages are involved.

[Nav](../src/components/Nav.tsx) stores whether the mobile drawer is open. While open, it saves the body's overflow value and disables background scrolling. Closing the drawer restores that value. The component listens for Escape and for a transition to desktop width, then removes the listeners on cleanup.

The form keeps a submission status and an error message in React state. Its input values live in the form elements. See [Contact form](CONTACT_FORM.md) for submission and reset behavior.

## Build boundaries

The [Vite configuration](../vite.config.ts) resolves `@` to `src` and uses `/DevOps/` as the base path. [TypeScript](../tsconfig.app.json) maps the same alias for type checking. The build emits the application bundle and stylesheet under `dist/assets/`.

Vite copies [public](../public) into the output root. This keeps the favicon, manifest, social preview and sitemap at stable URLs. Sharing metadata lives in the HTML head and is available before the client renders.

[Development](DEVELOPMENT.md) · [Content management](CONTENT_MANAGEMENT.md) · [Deployment](DEPLOYMENT.md)
