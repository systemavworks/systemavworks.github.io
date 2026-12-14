# Systema Vworks — AVStack

[![Website](https://img.shields.io/badge/Web-avstack.es-8b5cf6?style=flat-square&logo=googlechrome&logoColor=white)](https://avstack.es)
[![Cloudflare Pages](https://img.shields.io/badge/Hosted-Cloudflare_Pages-F38020?style=flat-square&logo=cloudflare&logoColor=white)](https://avstack.es)
[![License](https://img.shields.io/badge/License-Apache_2.0-06b6d4?style=flat-square)](LICENSE)
[![PWA](https://img.shields.io/badge/PWA-Ready-10b981?style=flat-square)](https://avstack.es/manifest.json)
[![SAT a domicilio](https://img.shields.io/badge/SAT-Reparaci%C3%B3n%20a%20domicilio-8b5cf6?style=flat-square)](https://avstack.es/reparacion/)
[![Performance](https://img.shields.io/badge/Assets-Optimizados-10b981?style=flat-square)](#-assets--rendimiento)

Sitio web corporativo de **Systema Vworks / AVStack** — equipo de Desarrollo Web Fullstack y Android con sede en Andalucía, España. Construido con HTML, CSS y JavaScript puro. Sin frameworks. Sin tracking. Privacidad por diseño.

---

## ⚡ Servicios

| Área | Tecnologías |
|---|---|
| Desarrollo Web Corporativa | HTML5, CSS3, JavaScript, React, Node.js, SEO técnico |
| E-commerce & PWAs | WooCommerce, Stripe, Service Workers, offline-first |
| Apps Android Nativas | Kotlin, Jetpack Compose, Room, Coroutines, Flow |
| Fullstack Android + Backend | Kotlin + Node.js/Java Spring, API REST, PostgreSQL, auth JWT |
| Backend & APIs | Node.js, Java Spring Boot, REST, GraphQL, PostgreSQL |
| Pentesting & Ciberseguridad | OWASP Top 10, SQLi, XSS, auditoría, hardening |
| Diseño de Marca & Identidad | Naming, logotipo, paleta, tipografía, guía de estilo |
| Plataforma Digital PYMEs | Web multi-sector, PWA, gestión online, multi-local |
| Mantenimiento & Soporte | Monitorización, actualizaciones, soporte post-lanzamiento |
| Reparación a domicilio (SAT integral) | Ordenadores, portátiles, móviles, tablets, impresoras y redes Wi-Fi — Sevilla capital, área metropolitana y Aljarafe (Alcalá de Guadaíra, Dos Hermanas, Utrera, Mairena del Alcor…) · [/reparacion/](https://avstack.es/reparacion/) |

---

## 🔧 Reparación a domicilio — [`/reparacion/`](https://avstack.es/reparacion/)

Landing independiente para el servicio técnico integral a domicilio en **Sevilla capital**, su **área metropolitana** y el **Aljarafe** (Alcalá de Guadaíra, Dos Hermanas, Utrera, Mairena del Alcor, Tomares, Mairena del Aljarafe, Camas, etc.; particulares, locales y pequeños negocios). Un solo técnico, presupuesto cerrado antes de tocar el equipo y privacidad por diseño.

- **URL:** `https://avstack.es/reparacion/` → `reparacion/index.html` (sin build; rutas de assets root-absolute)
- **SEO:** `<title>` y meta description propios, `canonical` a `/reparacion/`, Open Graph + Twitter Card, entrada en `sitemap.xml`, mención en `llm.txt` y precache en `sw.js` (`CACHE_VERSION = 'avstack-v4'`)
- **Datos estructurados:** JSON-LD `@graph` con `Service` + `LocalBusiness` (`@id https://avstack.es/#business`, `telephone +34611085046`, geo Sevilla) + `BreadcrumbList`; FAQ con microdata `FAQPage`
- **Contenido:** lo que reparamos (situaciones reconocibles), por qué a domicilio, 7 servicios (sobremesa, portátiles, móviles/tablets, redes y Wi-Fi, impresoras, datos/copias, mantenimiento de negocios), proceso en 4 pasos, zonas de cobertura (Sevilla capital, área metropolitana, Aljarafe y remoto) y FAQ de 6 preguntas
- **Conversión:** WhatsApp (`wa.me/34611085046`) con mensaje precargado por servicio y por tipo de avería, email `contacto@avstack.es` y teléfono `tel:+34611085046` (visible `611 08 50 46`)
- **Enlaces visibles desde la home** (`index.html`):
  1. Nav principal → `A domicilio`
  2. Hero → botón `🛠️ Reparación a domicilio`
  3. Tarjeta `08` de la rejilla de servicios
  4. Footer → `Servicios → Reparación a domicilio`

> `about.html` enlaza también a `/reparacion/` desde su hero (bio + etiqueta) y su footer. El teléfono **+34 611 08 50 46** es el único número del sitio: se usa en JSON-LD (`telephone`), `tel:`, `wa.me/` y texto visible.

## 💼 Proyectos destacados

### 🤖 Apps Android Nativas & Fullstack
**Tipo:** App Android + Backend completo  
**Stack:** Kotlin, Jetpack Compose, Room, Coroutines/Flow + Node.js / Java Spring Boot, REST API, PostgreSQL, JWT  
Desarrollo fullstack completo: app Android nativa conectada a un backend robusto y seguro. Arquitectura limpia (Clean Architecture + MVVM), testing, CI/CD con GitHub Actions y despliegue en producción. El cliente recibe el código fuente completo, tanto del móvil como del servidor.

---

### 🛡️ GuardianOS Shield
**Tipo:** App Android nativa · Open Source  
**Stack:** Kotlin, Jetpack Compose, Room, DNS-over-HTTPS  
Aplicación de control parental con filtrado DNS local. Privacidad 100%, sin tracking, sin servidores externos. Distribuida bajo licencia **Apache 2.0**.  
🔗 [guardianos.es](https://guardianos.es) · [github.com/systemavworks](https://github.com/systemavworks)

---

### 🏢 Plataforma Digital para PYMEs
**Tipo:** Web multi-sector a medida  
**Stack:** HTML5, CSS3, JavaScript / React, Node.js, PWA  
Solución web adaptable a cualquier sector: hostelería, mecánica, marketing, ventas, agencias de viaje, etc. Incluye gestión online, presencia profesional y PWA offline-first adaptada al negocio.

---

### 🌐 Webs Corporativas
**Tipo:** Sitios web profesionales  
**Stack:** React, Node.js, SEO técnico, diseño responsive  
Desarrollo de webs corporativas, landings y portales para empresas. Optimizadas para SEO, rápidas y adaptables a cualquier dispositivo.

---

### 📲 Apps Web Progresivas (PWA)
**Tipo:** Aplicaciones web instalables  
**Stack:** Service Workers, IndexedDB, Web App Manifest, Fullstack  
Aplicaciones web instalables que funcionan sin conexión. Experiencia nativa en móvil y escritorio sin pasar por las tiendas. Actualizaciones transparentes y rendimiento extremo.

---

### 🔐 Pentesting & Ciberseguridad Web
**Tipo:** Auditoría de seguridad ofensiva  
**Stack:** OWASP Top 10, Burp Suite, SQLi, XSS, auth bypasses, hardening  
Simulación de ataques reales sobre webs y aplicaciones para detectar vulnerabilidades antes que un atacante. Informe técnico detallado y plan de remediación. Cumplimiento RGPD y normativa aplicable.

---

### 🎨 Diseño de Marca & Identidad Visual
**Tipo:** Branding completo  
Creación de identidad visual desde cero: naming, logotipo, paleta de color, tipografía y guía de estilo. Marca coherente y profesional que transmite confianza en cada punto de contacto con el cliente.

---



## 📁 Estructura del proyecto

```
systemavworks.github.io/
├── index.html                   # Página principal (servicios, servidores, precios, stack, proyectos, FAQ, contacto)
├── about.html                   # Sobre mí / CV técnico
├── reparacion/
│   └── index.html               # Landing SEO — servicio técnico a domicilio (avstack.es/reparacion/)
├── 404.html                     # Página de error personalizada
├── manifest.json                # PWA manifest
├── sw.js                        # Service Worker (cache-first + network-first) — avstack-v4
├── robots.txt                   # SEO + bloqueo bots IA
├── sitemap.xml                  # Mapa del sitio: / · /about · /reparacion/
├── llm.txt                      # Info para agentes IA (llmstxt.org)
├── humans.txt                   # humanstxt.org
├── CNAME                        # Dominio personalizado → avstack.es
├── _headers                     # HTTP Security Headers (Cloudflare Pages)
├── _redirects                   # Redirecciones de rutas (Pages ignora hosts absolutos)
├── og-image.jpg                 # Open Graph 1200x630
├── googlef29856329764927f.html  # Verificación Google Search Console
├── .nojekyll                    # Evita el procesado Jekyll (compatibilidad GitHub Pages)
├── .well-known/
│   └── security.txt             # RFC 9116 — contacto de seguridad
├── .github/workflows/
│   └── deploy.yml               # Workflow CI
├── assets/
│   ├── logo-original.png        # Logo AV Works System — 242 KB / 500×500px (optimizado)
│   ├── logo-avstack.png         # Logo transparente (iconos, PWA) — 166 KB / 400×400px (optimizado)
│   ├── icon-192.png             # PWA icon 192x192
│   ├── icon-512.png             # PWA icon 512x512
│   ├── favicon.png              # Favicon principal (usado en <head>)
│   ├── favicon-16.png
│   ├── favicon-32.png
│   └── *_orig_backup.png        # Backups de los originales (optimizados con Pillow)
├── css/
│   └── styles.css               # Estilos (vanilla CSS, variables, dark theme)
├── js/
│   └── main.js                  # JS puro — scroll, animaciones, PWA register
└── legal/
    ├── aviso-legal.html
    ├── privacidad.html
    └── cookies.html
```

---

## 🖼️ Assets & Rendimiento

| Asset | Tamaño original | Tamaño optimizado | Dimensiones |
|---|---|---|---|
| `logo-original.png` | 2.6 MB | **242 KB** | 500×500 px |
| `logo-avstack.png` | 3.4 MB | **166 KB** | 400×400 px |
| `icon-192.png` | — | 67 KB | 192×192 px |
| `icon-512.png` | — | 445 KB | 512×512 px |

Los logos se muestran en la web a ~52px (CSS: `3.25rem`). La resolución actual es más que suficiente para pantallas Retina/HiDPI. La optimización se realizó con Python 3 + Pillow (Lanczos, compress_level=9).

Backups de los originales disponibles localmente en `assets/*_orig_backup.png` (no incluidos en el repositorio).

---

## 🚀 Despliegue

| Concepto | Valor |
|---|---|
| Hosting | **Cloudflare Pages** — proyecto `systemavworks-github-io` |
| Origen | Git → `systemavworks/systemavworks.github.io` · rama `main` |
| Dominio | `avstack.es` + `www.avstack.es` (custom domains del proyecto) |
| DNS / CDN | Cloudflare (`maya` / `norman.ns.cloudflare.com`) |
| SSL | Cloudflare **Full** + HSTS vía `_headers` (`max-age=63072000; includeSubDomains; preload`) |
| Cabeceras | `_headers` (CSP, Permissions-Policy, X-Frame-Options, cache) — activas en producción |
| Caché | Service Worker + Cloudflare Edge |

### Desplegar cambios

```bash
git add .
git commit -m "feat: descripción del cambio"
git push origin main
```

Cloudflare Pages compila y publica automáticamente el proyecto `systemavworks-github-io` en **avstack.es** (~30–60 s). No hay build: se sirve el repo tal cual. Las rutas `/foo.html` se redirigen solas a `/foo` (pretty URLs) y los directorios con `index.html` se sirven en `/foo/`.

### Servidor local

```bash
python3 -m http.server 8080
# → http://localhost:8080
# Landing a domicilio: http://localhost:8080/reparacion/
```

### Subdominios de reparación → `/reparacion/` (301)

La landing vive en una **carpeta** (`https://avstack.es/reparacion/`) para heredar la autoridad del dominio en Google: los subdominios se tratan como sitios separados y no suman ese posicionamiento. Si además se quiere usar `repara.avstack.es` o `sat.avstack.es` como marca, se configuran como **redirección permanente 301** hacia la carpeta.

En **Cloudflare → avstack.es → Rules → Redirect Rules → Create rule**:

1. **When incoming requests match:** `Hostname` `equals` `sat.avstack.es` (repetir regla para `repara.avstack.es` o usar `Hostname` `ends with` si se quiere wildcard).
2. **Then:** `Static redirect` → URL `https://avstack.es/reparacion/` · Status code `301`.
3. En **DNS** debe existir un registro proxied (nube naranja) para el subdominio: `CNAME sat → avstack.es` (Proxy: ON). Cloudflare aplica la Redirect Rule antes de llegar a Cloudflare Pages.

> **No** uses `_redirects` para esto: Cloudflare Pages solo admite orígenes con ruta (`/algo`) y **ignora** las líneas con hostname absoluto (por eso `https://www.avstack.es/* … 301!` no se aplica; `www.avstack.es` responde 200 porque es custom domain del mismo proyecto). Tanto el redirect de `www → apex` como el de subdominios se configuran en **Cloudflare → Rules → Redirect Rules**.
>
> Alternativa si no quieres reglas: añadir el subdominio como custom domain del proyecto Pages (sirve la misma web con 200; el `canonical` de `/reparacion/` apunta a `avstack.es/reparacion/`, así que Google consolida, pero el 301 es más limpio).

### Configuración recomendada de la zona (Cloudflare)

| Ajuste | Valor actual | Recomendado |
|---|---|---|
| Minimum TLS Version (SSL/TLS → Edge Certificates) | 1.0 | **1.2** |
| Always Use HTTPS | Off | **On** |
| Redirect `www → apex` | — (hoy `www.avstack.es` responde 200) | Redirect Rule 301: `www.avstack.es` → `https://avstack.es${uri.path}` |
| Redirect `sat.` / `repara.` → `/reparacion/` | — | Redirect Rule 301 (ver arriba) |
| SSL/TLS mode | Full | Full (strict) si el origen lo permite |
| HSTS en el borde | Off | Opcional: ya se emite vía `_headers` en las respuestas de Pages |

> Cloudflare Pages sirve `/reparacion/` como 200, redirige `/reparacion` (sin barra) con `308 → /reparacion/` y `/about.html` con `308 → /about`. El `service worker` precachea `/reparacion/` para uso offline.

---

## 🛠️ Stack técnico

- **Frontend:** HTML5 semántico, CSS3 custom properties, Vanilla JS (ES2020+)
- **PWA:** Service Worker con estrategia Cache-First (assets) + Network-First (HTML)
- **Fuentes:** Inter + JetBrains Mono (Google Fonts)
- **Iconos / assets:** Generados con Python 3 + Pillow
- **Sin dependencias de runtime:** 0 frameworks, 0 librerías JS externas
- **Privacidad:** Sin Google Analytics, sin cookies de terceros, sin tracking de ningún tipo

---

## 🔒 Seguridad

Headers HTTP configurados vía `_headers`:

```
Content-Security-Policy: default-src 'self'; script-src 'self' https://static.cloudflareinsights.com; ...
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=()
Access-Control-Allow-Origin: https://avstack.es
```

Cabeceras verificadas en producción (`curl -sI https://avstack.es/`): CSP, HSTS, `X-Frame-Options`, `Permissions-Policy`, `Referrer-Policy` y `Cache-Control` se sirven desde `_headers` de Cloudflare Pages.

Contacto de seguridad: `contacto@avstack.es` | [security.txt](/.well-known/security.txt)

---

## 📄 Licencia

Copyright 2026 Systema Vworks / AVStack  
Distribuido bajo licencia **Apache 2.0** — ver [LICENSE](LICENSE).

El logo, marca y nombre "Systema Vworks" / "AVStack" son propiedad de sus titulares y no están incluidos en la licencia open source.

---

## 📬 Contacto

- 🌐 [avstack.es](https://avstack.es)
- 🔧 [avstack.es/reparacion](https://avstack.es/reparacion/) — reparación a domicilio en Sevilla capital, área metropolitana y Aljarafe
- 📧 contacto@avstack.es
- 📞 +34 611 08 50 46 — [WhatsApp](https://wa.me/34611085046)
- 🐙 [github.com/systemavworks](https://github.com/systemavworks)
- 🛡️ [guardianos.es](https://guardianos.es) — GuardianOS Shield (proyecto open source)

> *Hecho con ❤️ en Andalucía, España.*
