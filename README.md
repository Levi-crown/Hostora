<p align="center">
  <img src="assets/banner.webp" width="100%" alt="Hostora home page showing the headline Git hosting on your Raspberry Pi or in our cloud, and a Raspberry Pi rack with blinking LEDs">
</p>

<h1 align="center">Hostora</h1>

<p align="center">
  <b>Git hosting on your Raspberry Pi, or in the cloud. Ongoing project, not finished yet.</b><br>
  <sub>Push to GitHub and Hostora builds the site, puts it online and sets up HTTPS.</sub>
</p>

> [!NOTE]
> Hostora is still in development and is not finished yet. This repository only holds the overview and public tour while the dashboard and deployment flow are still being worked on. Source code and public releases are not published here yet.

<br>

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/home.jpg" width="400" alt="Hostora home page with the headline, Install on my Raspberry Pi and Use Hostora Cloud buttons, and the Raspberry Pi rack backdrop"></td>
    <td align="center"><img src="assets/screenshots/install.jpg" width="400" alt="Two ways to get started: Hostora Local on a Raspberry Pi and Hostora Cloud"></td>
  </tr>
  <tr>
    <td align="center"><sub>Home</sub></td>
    <td align="center"><sub>Two ways to get started</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/pricing.jpg" width="400" alt="Simple monthly pricing comparing Hobby, Pro, Team and self-hosted Hostora Local"></td>
    <td align="center"><img src="assets/screenshots/pipeline.jpg" width="400" alt="Deploy pipeline preview showing GitHub webhook build steps, Domains and Pi node tabs"></td>
  </tr>
  <tr>
    <td align="center"><sub>Pricing</sub></td>
    <td align="center"><sub>Deploy pipeline</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/domains.jpg" width="400" alt="Custom domains section showing direct Caddy 2 HTTPS and Cloudflare Tunnel for home fiber behind CGNAT"></td>
    <td align="center"><img src="assets/screenshots/security.jpg" width="400" alt="Security defaults and open-source stack licenses"></td>
  </tr>
  <tr>
    <td align="center"><sub>Custom domains and CGNAT</sub></td>
    <td align="center"><sub>Security and stack</sub></td>
  </tr>
</table>

## Take the tour

<table>
  <tr>
    <td align="center"><img src="assets/tour/pipeline.webp" width="400" alt="Switching between the Deploy flow, Domains and Pi node preview tabs"></td>
    <td align="center"><img src="assets/tour/domains.webp" width="400" alt="Switching between Direct public IP with Caddy 2 and Home fiber CGNAT with Cloudflare Tunnel"></td>
  </tr>
  <tr>
    <td align="center"><sub>Deploy flow, domains and Pi node</sub></td>
    <td align="center"><sub>Direct IP and home fiber (CGNAT)</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/tour/overview.webp" width="400" alt="Scrolling through the Hostora landing page from the hero section through setup and pricing"></td>
    <td align="center"><img src="assets/tour/mobile.webp" width="190" alt="The Hostora landing page on a phone"></td>
  </tr>
  <tr>
    <td align="center"><sub>Landing page walkthrough</sub></td>
    <td align="center"><sub>On your phone</sub></td>
  </tr>
</table>

## About

Hostora puts your websites online straight from a GitHub repository. Connect a repo, push to your branch, and Hostora clones the code, builds it, and gives it a live address with HTTPS.

Most hosting platforms put free sites to sleep, charge as soon as you need a small backend, or leave you fighting router settings when you try to self-host on home fiber. Hostora gives you a way around that, whether you have your own hardware or not.

There are two editions. **Hostora Local** runs on your own Raspberry Pi. You flash Raspberry Pi OS Lite, run one install command, and the Pi becomes your own host with no account, no monthly bill and no site limits. If your home internet is behind CGNAT on PLDT, Globe or Converge, it generates a Cloudflare Tunnel config so your custom domains still work without opening router ports. **Hostora Cloud** is for anyone without a Pi. You sign in, pick a GitHub repo and deploy to Fly.io, with free static hosting on Hobby and paid plans for always-on server apps.

I am building Hostora in the Philippines, and it is still a work in progress. The dashboard, real Raspberry Pi installs and live cloud deploys are not finished yet, so this page only shows the public site for now.

## What it does

### Git deployments

- Reads `package.json` and picks build settings for Vite, React, Vue, Svelte, SvelteKit, Astro, Next.js, Express, Hono and plain HTML.
- Triggers a new build on every push through signed GitHub webhooks.
- Streams build logs as they run, keeps deployment history and lets you roll back to an earlier build.

### Domains behind any ISP

- Configures Caddy 2 with automatic Let's Encrypt HTTPS when your server has a public IP.
- Generates `cloudflared-config.yml` for home fiber lines behind CGNAT (such as PLDT, Globe and Converge) so your sites stay reachable without opening router ports.

### Security

- Hashes passwords with Argon2id and supports GitHub and Google sign-in.
- Encrypts stored tokens and environment variables on disk with AES-256-GCM.
- Binds the local control plane to `127.0.0.1` and configures UFW (ports 22, 80 and 443) and fail2ban during Raspberry Pi setup.

### Still in progress

- Finishing the dashboard screens and deployment controls.
- Testing real installs on a Raspberry Pi and live builds on Fly.io.
- Moving PayMongo checkout (GCash, Maya, GrabPay and cards) from test mode to live.
- Adding abuse limits for free Cloud accounts.

## Built with

<p>
  <a href="https://bun.sh"><img src="https://img.shields.io/badge/Bun-000000?style=for-the-badge&logo=bun&logoColor=white" alt="Bun"></a>
  <a href="https://www.typescriptlang.org"><img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"></a>
  <a href="https://svelte.dev"><img src="https://img.shields.io/badge/Svelte-FF3E00?style=for-the-badge&logo=svelte&logoColor=white" alt="Svelte"></a>
  <a href="https://hono.dev"><img src="https://img.shields.io/badge/Hono-E36002?style=for-the-badge&logo=hono&logoColor=white" alt="Hono"></a>
  <a href="https://tailwindcss.com"><img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS"></a>
  <a href="https://www.sqlite.org"><img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite"></a>
  <a href="https://caddyserver.com"><img src="https://img.shields.io/badge/Caddy-1F88C0?style=for-the-badge&logo=caddy&logoColor=white" alt="Caddy"></a>
  <a href="https://www.raspberrypi.com"><img src="https://img.shields.io/badge/Raspberry_Pi-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white" alt="Raspberry Pi"></a>
</p>

Hostora is a Bun and TypeScript monorepo with a Hono API, SQLite in WAL mode, and a Svelte 5 interface styled with Tailwind CSS. Hostora Local runs on a Raspberry Pi behind Caddy 2, and Hostora Cloud sends builds to Fly.io.

## Contact

Have a question or want to follow progress on Hostora? Message me on Telegram.

<a href="https://t.me/levicrown"><img src="https://img.shields.io/badge/Telegram-@levicrown-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Message @levicrown on Telegram"></a>

## Support

If you like my projects, you can buy me a coffee.

<a href="https://buymeacoffee.com/LevNotFound"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" height="44" alt="Buy me a coffee"></a>

<br>
<br>

<p align="center">
  <sub>Made in the Philippines by <a href="https://github.com/Levi-crown">Levi Crown</a></sub>
</p>
