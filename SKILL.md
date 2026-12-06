---
name: estado-sitio
description: |
  Diagnosticar el estado actual de un sitio web de forma extensiva y eficiente en una sola pasada. Activar con "estado del sitio", "revisa este sitio", "diagnostica <url>", "/estado-sitio <url>", "check de salud del sitio". Examina HTTP, TLS, headers, SEO, Core Web Vitals, consola y red, enlaces rotos, accesibilidad, seguridad, responsive y stack detectado. Salida compacta con severidad y evidencia, sin dumps. No modifica archivos.
  Use when the user asks for a current-state audit, health check, or "is everything working" for a URL.
metadata:
  version: "1.0.0"
---

# Estado de sitio

Diagnóstico extensivo, una sola pasada, salida corta. **Solo lectura**: no modificar archivos del sitio.

## 1. Principios

- **Extensivo pero acotado:** cubrir 10 áreas, una medición cada una.
- **Eficiente:** paralelizar lo independiente; un solo navegador; sin screenshots masivos (uno por breakpoint como máximo).
- **Compacto:** máximo ~40 líneas de salida. Severidad + evidencia, nunca volcados crudos.
- **No inventar:** si una métrica no se pudo medir, poner `NO MEDIDO` y la razón. Nunca estimar.

## 2. Procedimiento

### Paso 0 — Preparar
Recibir la URL. Si no viene, pedirla. Normalizar a `https://<host>/`.

### Paso 1 — Capa HTTP (paralelo)
```
curl -sS -I -L --max-time 20 <url>            -> código final, redirects, servidor
curl -sS -o /dev/null -w '%{http_code} %{time_total} %{size_download}' <url>
```
Registrar: código, redirects, TTFB aproximado, tamaño.

### Paso 2 — TLS
```
echo | openssl s_client -servername <host> -connect <host>:443 2>/dev/null | openssl x509 -noout -dates -issuer
```
Registrar: emisor, días restantes. Si <30 días, HIGH.

### Paso 3 — Headers de seguridad
Check: `strict-transport-security`, `content-security-policy`, `x-content-type-options`, `x-frame-options`, `referrer-policy`, `permissions-policy`.
Ausencia de HSTS o CSP -> HIGH; el resto -> MEDIUM.

### Paso 4 — SEO y metadatos
Con el navegador (snapshot/eval): `<title>`, meta description, canonical, hreflang, OG, robots, sitemap y robots.txt (curl).
Sin title/description -> HIGH. Duplicados -> MEDIUM.

### Paso 5 — Consola y red
`browser.console start` -> navegar -> `read errorsOnly` -> `stop`.
También `browser.network` para requests fallidos (4xx/5xx).
Cualquier uncaught error -> HIGH.

### Paso 6 — Core Web Vitals
Usar skill `core-web-vitals` si está disponible. Si no, `performance.getEntriesByType('navigation')` + `PerformanceObserver` para LCP/CLS.
Registrar LCP, CLS, INP con nota de laboratorio (no campo).

### Paso 7 — Accesibilidad
Skill `accessibility-check` o `i18n-rtl-audit` si aplica. Mínimo: contraste, alt text, labels, headings, foco.
Errores AA -> HIGH.

### Paso 8 — Enlaces y assets
Skill `broken-link-scan`. Mínimo: estado de links internos + imágenes con error de carga.
404 internos -> MEDIUM.

### Paso 9 — Responsive
`browser.emulate` en 390 / 768 / 1440 + `browse.screenshot` (1 por breakpoint).
Buscar desborde horizontal: `document.documentElement.scrollWidth > clientWidth`.
Desborde -> HIGH.

### Paso 10 — Stack detectado
`curl` del HTML + headers + `window` globals (React/Next/WP/Elementor).
Solo para contexto: versiones obsoletas -> MEDIUM si son conocidas y verificadas.

## 3. Salida (formato fijo)

```markdown
# Estado de <url> — <fecha>

| Área | Estado | Evidencia |
|---|---|---|
| HTTP | OK 200 · 0 redirects · TTFB 0.2s | curl -I |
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
- HIGH: <ítem> — <evidencia> — <fix mínimo>
- MEDIUM: ...
- NO MEDIDO: <área> — <razón>

## Acción inmediata recomendada
<una sola línea>
```

## 4. Regla económica

- Un solo tab, una sola pasada, máximo 3 screenshots.
- Si el sitio no responde en 20s: reportar `INACCESIBLE` con el error exacto y terminar. No reintentar en bucle.
- No ejecutar `npm`, builds ni instalaciones: esto es diagnóstico, no reparación.
