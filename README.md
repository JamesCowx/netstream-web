<h1 align="center">NetStream Web Client</h1>

<p align="center">
  <img src="https://img.shields.io/github/license/JamesCowx/netstream-web?color=7c3aed" alt="License">
  <img src="https://img.shields.io/badge/built%20with-React%2019-61dafb" alt="React">
  <img src="https://img.shields.io/badge/bundler-Webpack%205-8dd6f9" alt="Webpack">
</p>

Polished futuristic web interface for the [NetStream](https://github.com/JamesCowx/netstream-server) media server. Built with React, TypeScript, and Webpack.

## Quick Start

```bash
git clone https://github.com/JamesCowx/netstream-web.git
cd netstream-web
npm ci
npm run build:production
```

Output goes to `dist/`. Copy into the server's `wwwroot` or `netstream-web` directory.

## Development

```bash
npm install
npm start          # Dev server at localhost:8080
```

## Deployment

The build output is meant to be served by the [NetStream server](https://github.com/JamesCowx/netstream-server). Copy `dist/` contents to:
- `NetStream.Server/wwwroot/` (for local dev)
- `/app/netstream-web/` (Docker deployment)

