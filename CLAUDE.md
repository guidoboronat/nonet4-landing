# nonet4-landing — contexto

Hub público en `https://home.nonet4.com`.
Un solo `index.html` dark mobile-first con cards a los subdominios públicos de nonet4.com.

## Stack
Zero deps, zero build. `python3 -m http.server 3007 --bind 127.0.0.1` bajo PM2.

## Agregar un servicio nuevo
1. Agregar 1 card al `index.html`
2. Si el servicio es nuevo con dominio propio, agregar ingress en `~/.cloudflared/config.yml` + CNAME en Cloudflare

## Deployment
- PM2: `nonet4-landing` :3007
- Deploy = `git pull && pm2 restart nonet4-landing`

## Sin auth (es el hub público).
