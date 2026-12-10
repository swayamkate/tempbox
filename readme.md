# TempBox (tempbox.site)

A modern, high-performance, and privacy-focused temporary email web application built with serverless architecture and hosted on Cloudflare Pages.

## Features

* **Instant Disposable Inboxes:** Generate secure, anonymous email addresses instantly with a single click.
* **Dual-API Provider Routing:** Intelligently fetches domains from multiple mail networks (`mail.tm` and `mail.gw`) to provide a wide variety of available domain extensions.
* **Live Email Polling:** Automatically checks for incoming emails every few seconds without requiring manual page refreshes.
* **Rich HTML & Text Viewer:** Preview HTML or plain text emails in a sandboxed viewer.
* **Modern UI/UX:** Clean, responsive SaaS-style interface designed with Plus Jakarta Sans and smooth smooth transitions.

## Tech Stack

* **Frontend:** Vanilla JavaScript, HTML5, CSS3 (Custom design system with CSS variables).
* **Mail API:** The browser calls the [mail.tm](https://mail.tm) and [mail.gw](https://mail.gw) APIs directly.
* **Hosting:** Cloudflare Pages & GitHub.

## Project Structure

```text
├── index.html        # Main frontend interface and application logic
├── privacy.html      # Privacy Policy and Terms of Service legal pages
└── README.md         # Project documentation
