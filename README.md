# OneStock Fraud Status Extension

A small static page, meant to run as a OneStock back-office extension, that shows an order's fraud status as a coloured badge.

- On load it posts `extension_ready` to the parent frame and waits for an `onestock_data` message.
- It reads the value from `custom.fraud_status` (set by `CONFIG.FIELD_PATH` in `index.html`). If the value isn't in the payload, it fetches the order from the OneStock API.
- `CONFIG.STYLES` controls which values show as green, amber or red.

Hosted with GitHub Pages; there is no build step.
