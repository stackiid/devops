# Contact form

The **say hello** link scrolls to `#contact`. The visitor can send a message, follow a social link or open the booking page. Only the message form uses Formspree.

## Configuration

[Contact.tsx](../src/components/Contact.tsx) defines `FORMSPREE_ENDPOINT`. Both the form action and the JavaScript request use this value. The supplied endpoint is active in development builds as well as production builds.

Changing `PROFILE.email` updates the displayed address. To route submissions elsewhere, configure the recipient in Formspree or replace the endpoint with a form you control. LinkedIn, GitHub and Calendly destinations come from `PROFILE.links` in [portfolio.ts](../src/data/portfolio.ts).

## Request fields

| Field      | Purpose                                               |
| ---------- | ----------------------------------------------------- |
| `name`     | Required sender name                                  |
| `email`    | Required address checked by the browser's email input |
| `message`  | Required message text                                 |
| `_subject` | Hidden notification subject                           |
| `_gotcha`  | Hidden spam check that visitors leave empty           |

React creates the form when the portfolio mounts. The browser applies HTML validation before the submit handler runs. The handler prevents navigation, reads `FormData` and sends a POST request with `Accept: application/json`. The request body uses form data even though the requested response is JSON.

## Submission states

| State     | Behavior                                                                              |
| --------- | ------------------------------------------------------------------------------------- |
| `idle`    | The submit button is available.                                                       |
| `sending` | The button displays a sending label and remains disabled during the request.          |
| `ok`      | A successful response resets the form and displays a status message for five seconds. |
| `error`   | The form keeps its values and displays an alert. The visitor can retry.               |

For an unsuccessful response, the handler joins the messages in the returned `errors` array when available. If it cannot read an error list, it uses a fallback message. An accepted request confirms receipt by the submission service. Inbox delivery is a separate step.

## Test without sending email

Use a local browser test with network interception and fictional values. Intercept the configured Formspree address before interacting with the form. Keep outbound requests blocked during the test.

1. Submit the blank form. Check that browser validation stops the request. Repeat with an invalid email address.
2. Enter a name, a valid test address such as `reader@example.com` and a short message.
3. Return HTTP 422 with `{"errors":[{"message":"Check the address"}]}`. Verify that the alert shows the supplied message and all three fields retain their values.
4. Retry with a simulated successful response. Check that the fields clear and the confirmation disappears after five seconds.
5. Simulate a network failure. Confirm that the alert appears and the button becomes available again.

Do not put personal messages or complete request bodies into issue reports.

[Privacy](../PRIVACY.md) · [Support](../SUPPORT.md) · [Development](DEVELOPMENT.md)
