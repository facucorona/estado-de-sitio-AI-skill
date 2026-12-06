<div align="center">

# 🩺 estado-de-sitio-AI-skill

**Un chequeo médico completo para tu sitio web. En una sola pasada, sin dumps, sin vueltas.**

HTTP · TLS · Headers · SEO · Consola · CWV · A11y · Links · Responsive · Stack

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-compatible-8b5cf6)](https://skills.sh)
[![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Codex%20%7C%20OpenCode%20%7C%20Cursor-0ea5e9)](#compatibilidad)
[![Read-only](https://img.shields.io/badge/read--only-no%20modifica%20nada-22c55e)](#principios)

<sub>A one-pass, read-only website health check for AI agents. Extensive coverage, compact output, zero guessing.</sub>

</div>

> [!TIP]
> Ideal antes de pasar a producción: te dice **qué está roto, con qué evidencia y cuál es el fix mínimo** en menos de 40 líneas.

---

## 🤔 ¿Qué hace?

Le pasás una URL y el agente la audita de punta a punta, una sola vez, en paralelo donde se puede:

| Área | Qué verifica |
|---|---|
| 🌐 HTTP | Código final, redirects, TTFB, tamaño de respuesta |
| 🔒 TLS | Emisor del certificado y días restantes (alerta si < 30) |
| 🛡️ Headers | HSTS, CSP, X-Content-Type-Options, X-Frame-Options, Referrer-Policy, Permissions-Policy |
| 🔎 SEO | title, meta description, canonical, hreflang, OG, robots, sitemap |
| 🧠 Consola y red | Errores JS no capturados y requests 4xx/5xx |
| ⚡ Core Web Vitals | LCP, CLS, INP (nota de laboratorio, nunca se inventan) |
| ♿ Accesibilidad | Contraste, alt text, labels, jerarquía de headings, foco |
| 🔗 Links y assets | Enlaces internos rotos e imágenes que no cargan |
| 📱 Responsive | 390 / 768 / 1440 + detección de desborde horizontal |
| 🧬 Stack | Framework y hosting detectado; versiones obsoletas solo si se verifican |

## 📤 Salida típica

```markdown
# Estado de https://tusitio.com — 2026-12-06

| Área | Estado | Evidencia |
|---|---|---|
| HTTP | OK 200 · 0 redirects · TTFB 0.21s | curl -I |
| TLS | OK · 68 días | openssl |
| Headers | 2/6 faltan (CSP, HSTS) | curl -I |
| SEO | title OK · description falta | snapshot |
| Consola | 1 error JS | console errorsOnly |
| CWV | LCP 1.8s · CLS 0.02 (lab) | performance API |
| A11y | 3 contrast failures | axe |
| Links | 2 internos 404 | broken-link-scan |
| Responsive | desktop OK · mobile overflow 42px | eval scrollWidth |
| Stack | Next 14 · Vercel | headers + HTML |

## Hallazgos (severidad)
- HIGH: CSP ausente → agregar política `default-src 'self' https:` ...
- MEDIUM: meta description duplicada → escribir una única por página
- NO MEDIDO: LCP de campo → requiere datos reales (CrUX)

## Acción inmediata recomendada
Agregar CSP y corregir el overflow mobile antes del próximo deploy.
```

## 📦 Instalación

Con el CLI de [skills.sh](https://skills.sh) (recomendado):

```bash
npx skills add facucorona/estado-de-sitio-AI-skill
```

Global:

```bash
npx skills add facucorona/estado-de-sitio-AI-skill -g
```

Con [autoskills](https://github.com/midudev/autoskills) (si ya está en el registry curado):

```bash
npx autoskills
```

## 🚀 Uso

```
“estado del sitio”
“revisa este sitio”
“diagnostica https://tusitio.com”
“/estado-sitio https://tusitio.com”
“check de salud del sitio”
```

> [!IMPORTANT]
> La skill es **solo lectura**: no modifica archivos, no corre `npm`, no hace builds. Diagnostica; no repara. Si el sitio no responde en 20 s, reporta `INACCESIBLE` con el error exacto y termina (sin bucles).

## 💡 Principios

- **Extensivo pero acotado** → 10 áreas, una medición cada una.
- **Eficiente** → paraleliza lo independiente, un solo navegador, máximo 3 screenshots.
- **Compacto** → ~40 líneas de salida con severidad + evidencia.
- **Honesto** → lo que no se pudo medir se marca `NO MEDIDO` con la razón. Nunca se estima.

## 🤝 Compatibilidad

Funciona en cualquier agente que soporte [Agent Skills](https://skills.sh): **Claude Code**, **Codex**, **OpenCode**, **Cursor**, **Gemini CLI**, **GitHub Copilot** y más.

## Contribuir

¿Falta un área de diagnóstico? Abrí un issue con la métrica, cómo medirla barato y un ejemplo de salida. PRs bienvenidos.

## 📄 Licencia

[MIT](LICENSE) © 2026 FacuCorona
