# n8n-nodes-wachatty

An [n8n](https://n8n.io) community node for sending WhatsApp messages through the [WaChatty](https://wachatty.com) API: text, media, documents, and interactive messages (buttons, lists, carousels).

WaChatty is a WhatsApp gateway. You connect a WhatsApp number in WaChatty, get an API key, and this node sends messages from that number inside your n8n workflows.

[Installation](#installation) · [Credentials](#credentials) · [Operations](#operations) · [Compatibility](#compatibility) · [Resources](#resources)

## Installation

Follow the [community nodes installation guide](https://docs.n8n.io/integrations/community-nodes/installation/) in the n8n documentation. The package name is `n8n-nodes-wachatty`.

## Credentials

Create a **WaChatty API** credential in n8n with:

| Field | Value |
|---|---|
| API Key | Your WaChatty API key, from your WaChatty account |
| Base URL | Your WaChatty API base URL (default `https://custom2.waghl.com`) |

New to WaChatty? Create an account and get an API key at [wachatty.com](https://wachatty.com).

The credential test calls `POST {Base URL}/authenticate-apikey`.

## Operations

All operations share two fields:

- **Sender** — the WhatsApp device ID connected in WaChatty (for example `9117888936041608`), not the phone number.
- **Recipient** — the recipient's WhatsApp number in international format, digits only, no `+` (for example `14155552671`). Several recipients can be separated with `|`.

| Operation | Fields | API endpoint |
|---|---|---|
| Send Text Message | Message | `POST /send-message` |
| Send Media | Media Type (image, video, audio), Media URL, Caption, Send as Voice Note (audio) | `POST /send-media` |
| Send Document | Document URL, Caption | `POST /send-document` |
| Send Interactive Buttons | Message, Title, Footer, Header Media URL, 1–3 Buttons | `POST /send-interactive` |
| Send Interactive List | Message, Title, Footer, List Button Text, Sections with Items | `POST /send-interactive` |
| Send Interactive Carousel | Message, 2–10 Cards, each with body, image and up to 2 buttons | `POST /send-interactive` |

### Button types

Buttons (on interactive buttons and carousel cards) can be:

| Type | Extra field | Notes |
|---|---|---|
| Quick Reply | Unique ID | The ID is returned when the user taps the button |
| Website URL | URL | Opens a link |
| Phone Call | Phone Number | International format with `+` |
| WhatsApp Call | WhatsApp Number | Digits only |
| Copy Code | Copy Code | Copies text to the clipboard |

### List items

Each list section has a name and one or more items with a title, an optional description, and an ID that is returned when the user selects the item.

### Media URLs

Media, document, header and card images must be publicly reachable URLs.

## Example

`examples/send-text-message.json` is a workflow that sends a text message from a Manual Trigger. Import it, select your WaChatty API credential on the WaChatty node, and replace the sender and recipient.

## Compatibility

Built and tested with n8n 1.x using `@n8n/node-cli`. The node has no runtime dependencies.

## Resources

- [WaChatty](https://wachatty.com) — product, pricing and account
- [n8n community nodes documentation](https://docs.n8n.io/integrations/community-nodes/)
- Issues: [github.com/vaibhav-joon/wachatty/issues](https://github.com/vaibhav-joon/wachatty/issues)

## License

[MIT](LICENSE.md)
