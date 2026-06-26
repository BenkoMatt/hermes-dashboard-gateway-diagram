# Hermes Dashboard + Gateway Service Interaction

An interactive, dark-themed SVG diagram showing how the Hermes Agent **dashboard** and **gateway** services interact, and how they share the same `.hermes` state directory.

## View it

Open `index.html` in any modern browser, or serve it locally:

```bash
python3 -m http.server 8080
# http://localhost:8080
```

## What it illustrates

- `hermes-dashboard.service` serves the web UI.
- `hermes-gateway.service` runs the AI conversation engine and platform adapters.
- The dashboard forwards chat requests to the gateway's OpenAI-compatible API.
- Both services read from the same `.hermes` state (sessions, config, Honcho settings, logs).
- The gateway syncs memory to Honcho Cloud.

## Make it yours

Replace the placeholders in `index.html` with your own values:

- `your-server:9119` → your Hermes dashboard host and port
- `your-user-peer` / `your-workspace` → your Honcho peer and workspace names
- `.hermes` → your actual Hermes home path if different

## License

MIT
