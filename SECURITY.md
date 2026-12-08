# Security Policy

## Reporting a vulnerability

This repository is a **static website** — a single HTML file with no backend, no user accounts, no database, and no server-side code. There is very little attack surface, but if you find a genuine security issue (for example, a script injection or a malicious link on the page), please report it privately:

- Open a **private vulnerability report** via the GitHub **Security** tab → **Report a vulnerability**, or
- Email the maintainer at **roventistechnologies@gmail.com** with the subject `Security: suma-ravi-convention-hall`.

Please do not open a public issue for a security problem. Include what you found, where on the page, and how to reproduce it.

## Scope

In scope: the contents of this repository (`index.html`, `render.yaml`, workflows).

Out of scope: the venue itself, the hall's phone line, Render's platform, and Google Fonts — those belong to their own owners.

## What this site does and does not do

- It collects **no visitor data** — no forms, no cookies, no analytics.
- It runs **no server-side code** — nothing to patch on a server.
- The only external request is the Google Fonts stylesheet.
