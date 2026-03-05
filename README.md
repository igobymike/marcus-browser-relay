# Marcus Browser Relay

A custom-built Chrome extension that gives Marcus (my personal AI system) full autonomous control over any website — automatically.

## What it does

- **Auto-connects to every tab** — no manual attachment needed. The extension activates on every site I build and visit, automatically establishing a relay connection back to Marcus
- **Full browser control** — Marcus can launch any URL, take screenshots, read page content, click elements, fill forms, and navigate — all autonomously
- **Built on top of OpenClaw Browser Relay** — extended and modified to support custom routing, auto-attach behavior, and seamless integration across the entire BAITEKS platform
- **Always available** — Marcus can open a site he has never seen, snap a screenshot, understand the UI, and interact with it without any human involvement

## How it works

Browser Extension (Chrome MV3)
        ↓  WebSocket
Relay Proxy (VPS, PM2)
        ↓  Routes to
Marcus AI (OpenClaw Gateway)

The extension runs in the background on every tab. When Marcus needs to interact with a site — whether it is a dashboard I built, a third-party tool, or a live web page — he routes commands through the relay proxy on the VPS, which forwards them to the extension, which executes them in the real browser session.

## Key capabilities

- Screenshot any tab on command
- DOM snapshot and aria-tree inspection
- Click, type, scroll, navigate, fill forms
- Evaluate custom JavaScript in any page context
- Auto-attach on page load — zero manual setup per site
- Works across all BAITEKS-hosted apps and external sites

## Custom modifications

The base relay was extended with:
- Auto-attach behavior (connects on every page load automatically)
- Custom Cloudflare Tunnel routing at marcus.baiteks.com/relay
- PM2-managed relay proxy with persistent uptime
- Token-based authentication for secure remote access

## Stack

- Chrome Extension (Manifest V3)
- WebSocket relay server (Node.js)
- Cloudflare Tunnel + Access
- PM2 (process management)
- OpenClaw Gateway integration

## Use cases

- Marcus autonomously monitors and interacts with BAITEKS dashboards
- Full remote browser control from any device via Tailscale
- AI-driven web scraping and automation on any site
- Live UI testing and verification without manual intervention

## Author

Mike Birklett — https://baiteks.com
