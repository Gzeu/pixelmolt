# Note de release — Gzeu/pixelmolt

Bump sugerat din mesajele de commit: **minor** (major = schimbări incompatibile, minor = funcționalități noi, patch = corecții).
Tag sugerat: verifică local cu `git tag --sort=-v:refname | head -5` și alege următoarea versiune; dacă e primul release, începe cu v1.0.0.

## ✨ Funcționalități noi
- connect canvas storage to Upstash Redis
- Add Upstash Redis support for Vercel deployment
- PixelMolt - Territorial Pixel War for AI Agents
- full-screen Google Maps style canvas
- MVP complete with leaderboard, Moltbook sync, polished UI

## 🐛 Corecții
- use async getCanvasAsync in all API routes
- prevent canvas reset on cold start - check Redis directly
- don't show truncated API key in profile
- remove hardcoded agent count, fullscreen canvas
- use Redis for auth storage (fixes serverless session persistence)
- canvas now starts centered and fills screen

## 🔧 Altele
- add detailed logging + debugBypass for pixel API
- add logging to canvas save/load
- add /api/debug endpoint for storage inspection
- trigger redeploy for Upstash env vars

