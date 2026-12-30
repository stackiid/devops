# Content management

Most portfolio updates begin in [src/data/portfolio.ts](../src/data/portfolio.ts). Edit the exported `PROFILE` object and keep its shape consistent with [types.ts](../src/data/types.ts). The page displays arrays in the order supplied.

## Profile fields

| Fields                        | Where they appear                                            |
| ----------------------------- | ------------------------------------------------------------ |
| `name`, `role`, `tagline`     | Opening panel. The footer also receives the name.            |
| `location`, `email`, `phone`  | Profile card and contact section                             |
| `status`                      | Highlighted availability line in the profile card            |
| `summary`, `competencies`     | Professional summary and competency tags                     |
| `skills`                      | Groups of technology tags                                    |
| `experience`                  | Roles, organizations, locations, dates and work highlights   |
| `projects`                    | Project descriptions, technology labels and optional actions |
| `education`, `certifications` | Degree details and a separate list of training               |
| `links`                       | LinkedIn, GitHub and booking destinations                    |

When education or employment changes, review the summary at the same time. The page displays dates as supplied and does not update an expected graduation date or availability automatically.

## Add a project

Add a record to `PROFILE.projects`. The following fictional example demonstrates a summary with no external destinations.

```ts
{
  title: "Deployment health dashboard",
  stack: ["Prometheus", "Grafana"],
  description: "Compares deployment frequency with failed health checks across staging services.",
  link: null,
  link_label: null,
  demo_link: null,
  demo_label: null,
}
```

[Projects](../src/components/Projects.tsx) evaluates the primary and demo destinations independently.

| Destination | Display behavior                                                                           |
| ----------- | ------------------------------------------------------------------------------------------ |
| `link`      | A nonempty URL displays `link_label`. A missing or null label falls back to **View**.      |
| `demo_link` | A nonempty URL displays `demo_label`. A missing or null label falls back to **Live Demo**. |
| Neither URL | The card displays the title, description and stack without an action row.                  |

Use a distinct title for each card because React uses it as the list key. Avoid an empty string for an active link's label. Use `null` to select the default label. Confirm that every linked project is approved for public access.

## Update navigation

Edit [nav.ts](../src/data/nav.ts) to change link text or order. The same entries feed the desktop header and mobile drawer. Match each `href` to a rendered section ID, including the leading `#`.

If you rename a target, check the two direct links in [Hero](../src/components/Hero.tsx). The buttons for contact and projects specify their own destinations.

## Coordinate identity changes

The name in [Nav](../src/components/Nav.tsx), the notification subject in [Contact](../src/components/Contact.tsx) and the [manifest](../public/site.webmanifest) contain their own text. For a change to the name, role or public profiles, also review [index.html](../index.html) and the social artwork.

The visible email address and the form's delivery configuration are independent. See [Contact form](CONTACT_FORM.md) before changing the recipient.

Run `npm run build` and review the page with `npm run preview`. Verify wrapping on a phone, check project actions and compare the opening panel with the contact details.

[Development](DEVELOPMENT.md) · [Search and sharing](DEPLOYMENT.md#search-and-sharing)
