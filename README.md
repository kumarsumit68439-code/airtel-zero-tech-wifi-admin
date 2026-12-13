# Airtel Zero Tech WiFi Router Admin Panel

Modern, professional CPE / WiFi Router management interface inspired by Airtel Nokia/ZTE gateways and ZeroTouch models.

## Features
- Login (default: `admin` / `admin`)
- Live Dashboard (status, uptime, connected devices, signal)
- Wi-Fi 2.4 GHz / 5 GHz / Guest settings (SSID, password, security, channel)
- Connected Devices list with block option
- Internet / WAN status
- Parental Controls & Firewall basics
- **Certificate Viewer** (exact style matching real Nokia/Airtel CPE)
- System Information, Firmware, Reboot, Factory Reset simulation
- Fully client-side + localStorage persistence (settings survive refresh)
- Dark modern UI matching real CPE panels
- Responsive (mobile + desktop)
- Ready for Vercel one-click deploy

## Default Login
- **URL after deploy**: your-vercel-url
- Username: `admin`
- Password: `admin`

## Deploy on Vercel
1. Go to [vercel.com](https://vercel.com)
2. Import this GitHub repository
3. Deploy (no build command needed – pure static)

## Tech
- Pure HTML + Tailwind CSS (CDN) + Vanilla JS
- No backend required
- Works offline after first load

> This is a high-fidelity frontend recreation for educational / personal use. It does not connect to real Airtel hardware or official APIs.

Made for Airtel Zero Tech / Xstream Fiber style CPE experience.
