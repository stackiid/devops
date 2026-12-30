# Security

## Report a concern

Email [Muhammad Dawood](mailto:idavidkhann@gmail.com) with a short description of the issue, the affected URL and the observed impact. Ask for a private channel before sharing sensitive evidence. Keep personal correspondence and details of unresolved vulnerabilities out of public issues.

Use fictional visitor data when describing a reproduction. Include the browser, operating system, relevant section and the smallest set of steps that demonstrates the issue. Remove tokens, cookies and personal details from logs or attachments.

## What is public

The repository builds a static portfolio. Visitors can inspect the profile data, contact links, HTML metadata, JavaScript bundle and files under `public/`. The project summaries describe infrastructure work. The portfolio itself requires no AWS credentials or access to those systems.

The visible Formspree URL identifies the destination for visitor submissions. Keep account credentials and administrative tokens outside the client bundle. Browser validation and the hidden form field are limited checks, and recipients should treat incoming messages as untrusted.

## Maintenance checks

- Review changes to the form destination, social links and booking URL before merging.
- Confirm that published project descriptions and preview images contain no private infrastructure identifiers.
- When replacing the external icon stylesheet, review the resource URL and integrity value together in [index.html](index.html).
- Run the [contact checks](docs/CONTACT_FORM.md#test-without-sending-email) with intercepted requests.

See [Privacy](PRIVACY.md) for the information sent by the form and [Support](SUPPORT.md) for ordinary site problems.
