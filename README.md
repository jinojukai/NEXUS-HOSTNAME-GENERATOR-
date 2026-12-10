# NEXUS HOSTNAME GENERATOR

Static GitHub Pages starter for long reference links to:
- NEXUS Admin: https://jinojukai.github.io/ADMIN_PANEL/
- NEXUS Linkhack: https://jinojukai.github.io/Linkhack/

## What it does
- Generates a long URL on this GitHub Pages site with a random reference code.
- Routes only to the two fixed destinations above.
- Keeps all generation in the browser; no database or credentials are used.

## Important limitation
GitHub Pages cannot create arbitrary hostnames or subdomains. This project generates long URLs on its own Pages hostname only. The reference code is not stored or registered, and is not an authentication or access-control mechanism.

## Enable GitHub Pages
1. Open repository Settings → Pages.
2. Choose Deploy from a branch.
3. Select `main` and `/(root)`, then Save.
4. This repository is currently private. On GitHub Free, Pages generally requires a public repository. Do not change visibility until you have reviewed the source and approved making it public; public source code can be viewed by anyone.

## Safety
- Never put credentials, tokens, or backend secrets in this repository.
- Long URLs are not security. Protect Admin and backend data with real authentication and authorization policies.
- This project is separate from the two production repositories and does not modify their code or backends.
