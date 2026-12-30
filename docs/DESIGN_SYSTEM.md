# Design system

The portfolio takes its visual structure from a model card. The opening panel pairs a short professional introduction with a list of profile fields. Section headings repeat the key-and-value pattern, and tags group tools and competencies.

## Palette

[Tailwind configuration](../tailwind.config.js) defines the shared color names. The [global stylesheet](../src/styles/globals.css) sets the body background, selection colors, focus outlines and scrollbars.

| Token                 | Color                | Use                                                |
| --------------------- | -------------------- | -------------------------------------------------- |
| `ink`                 | `#0B121B`            | Page surface and text on amber controls            |
| `panel`               | `#121B27`            | Profile card, project cards and form fields        |
| `panel2`              | `#17222F`            | Skill tags and project stack labels                |
| `line`                | `#25313F`            | Borders and section rules                          |
| `fg`                  | `#EAEEF3`            | Headings and primary text                          |
| `muted`               | `#8B98A9`            | Paragraphs, captions and secondary links           |
| `amber`, `amber-soft` | `#E8A33D`, `#F2C077` | Primary actions, section keys, dates and focus     |
| `teal`, `teal-soft`   | `#3FA796`, `#6FC4B6` | Profile labels, technology tags and external links |

The page background combines a 44-pixel grid with a teal glow near the top. The [MD monogram](../public/favicon/favicon.svg) uses the same dark surface and teal accent.

## Typography

Space Grotesk sets the name, role and section titles. Inter carries paragraphs and form content. JetBrains Mono distinguishes metadata, skill tags, dates and action labels. The font request in [index.html](../index.html) and the CSS variables in the global stylesheet work together.

[Section](../src/components/Section.tsx) renders the short key separately from the heading. Keep the key compact so both elements fit on narrow screens. [Tag](../src/components/Tag.tsx) provides the rounded labels in About and Skills. Project cards use smaller rectangular stack labels.

## Responsive layout

| Width              | Expected behavior                                                           |
| ------------------ | --------------------------------------------------------------------------- |
| Below 640 px       | The introduction, projects, education and contact content stack vertically. |
| 640 through 767 px | The main grids use two columns. Navigation still opens in a drawer.         |
| 768 px and above   | The header shows the six section links directly.                            |

The content width is capped by `max-w-5xl`. Each shared section has a scroll offset so the sticky header leaves room for its title.

## Interaction checks

Use Tab to inspect the amber outline on links, buttons and inputs. Select text to verify the amber background and dark lettering. The reduced-motion media query removes smooth scrolling and shortens transitions.

The mobile menu exposes its open state through `aria-expanded`. The closed drawer is inert. Escape, a backdrop click, a section choice or a resize to desktop width closes an open drawer.

[Development checks](DEVELOPMENT.md#browser-checklist) · [Architecture](ARCHITECTURE.md)
