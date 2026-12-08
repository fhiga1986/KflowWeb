# Kondorflow — Sitio Web Oficial

**HG Next Gen Solutions** · Uruguay · Perú · LATAM · España · EE. UU.  
Landing page institucional en HTML/CSS/JS puro — sin frameworks externos.  
Lema: **Scale, Automate, Flow.**  
Posicionamiento: agencia de marketing digital, IA y TI que hace el trabajo que trae clientes (web, Google, contenido y WhatsApp automatizado) y es el área de TI de las empresas que no la tienen, con equipos en Uruguay y Perú para empresas de Latinoamérica, España y Estados Unidos (atención remota; sin sedes en España ni en EE. UU.). Uruguay va siempre antes que Perú (v5.9, 08/12/2026, pedido de Fernando).  
El `<title>` de la portada ("Agencia de Marketing Digital e IA | Uruguay, Perú y LATAM") no se cambia hasta abril de 2027; el 08/12/2026 solo se invirtió el orden de los países (decisión de Fernando).  
La etiqueta del H1 dice "Marketing digital, ingeniería y TI · Uruguay, Perú, LATAM, España y EE. UU." (v5.9, 08/12/2026; desde la v5.7, 04/12/2026, "ingeniería y TI"; en la v5.6, "Marketing digital y tecnología"): "agencia de marketing digital" sigue en el título, la descripción, el schema y el pie.  
Idiomas: español (`/`), inglés (`/en/`) y portugués de Brasil (`/pt/`).

## 📁 Estructura del repositorio

```
/
├── index.html                  ← Página principal en español (landing page completa)
├── en/index.html               ← Versión en inglés  (https://kondorflow.com/en/)
├── en/thank-you.html           ← Agradecimiento en inglés (destino del formulario de /en/)
├── pt/index.html               ← Versión en portugués de Brasil (https://kondorflow.com/pt/)
├── pt/thank-you.html           ← Agradecimiento en portugués (destino del formulario de /pt/)
├── thank-you.html              ← Agradecimiento tras enviar el formulario (/thank-you)
├── pago-exitoso.html           ← Página post-pago Mercado Pago
├── 404.html                    ← Página de error personalizada
├── CNAME                       ← Dominio personalizado GitHub Pages
├── sitemap.xml                 ← Mapa del sitio para Google (las 3 versiones, con hreflang)
├── robots.txt                  ← Permisos para buscadores
├── site.webmanifest            ← Config PWA (íconos icon-192 / icon-512)
│
├── og-image-es-v4.jpg          ← Imagen al compartir en redes y WhatsApp (1200×630), español (v5.9: Uruguay, Perú, LATAM,
│                                 España y EE. UU.; negro, cobalto y lima)
├── og-image-en-v4.jpg / og-image-pt-v4.jpg ← La misma imagen en inglés y en portugués
├── kondorlogo-circular.png     ← Logo en círculo con aro lima, 1024 px (datos estructurados: lo que Google asocia a la marca)
├── kondorlogo1.webp            ← Logo cóndor 640 px (barra, hero, menú y pie; el CSS lo recorta en círculo en barra y pie)
├── favicon.ico (16/32/48) / favicon-16x16.png / favicon-32x32.png / favicon-96x96.png ← Logo en círculo con aro lima
├── apple-touch-icon.png        ← 180 px, fondo cobalto sin transparencia (iOS pone negro en lo transparente)
├── icon-192.png / icon-512.png ← Íconos de la app web (manifest), en círculo
├── og-image.jpg / og-image-v2.jpg / og-image-en.jpg / og-image-pt.jpg / kondorlogo1.png / kondorlogo2.png ← Versiones anteriores (paleta violeta), ya sin uso en las páginas
├── og-image-es-v3.jpg / og-image-en-v3.jpg / og-image-pt-v3.jpg ← Imagen al compartir de la v5.0 a la v5.8 («Perú · Uruguay · LATAM»), ya sin uso en las páginas
│
└── logos de clientes (oficiales, con permiso de cada cliente; v5.8):
    ├── logo-save.webp              SAVE · tomasave.com
    ├── logo-isanat.webp            ISANAT · isanat.pe
    ├── logo-aquaflow.webp          Aquaflow · aquaflow.pe
    ├── logo-black-diamond.webp     Black Diamond Estudio · blackdiamondestudio.pe
    └── logo-amabilia.webp          Amabilia · amabilia.pe
```

Los arma `clientes/build_logos.py` del generador (fuera del repo) desde los archivos originales de cada cliente: encajados en
384×168 px (unas 2,3 veces lo que ocupan en pantalla), sin cambiar colores ni proporciones. Se muestran sin placa, con sus colores,
sobre la tarjeta; cargan diferidos (`loading="lazy"`) con su lugar reservado, y si uno no carga, la web muestra las iniciales
del cliente. Un cliente nuevo se suma solo con su permiso.

## 🧩 Servicios (sección por pilares)

| Pilar | Servicios |
|---|---|
| Atrae más clientes | Sitios web y landing pages · SEO · WordPress · Contenido para redes sociales |
| Vende y atiende 24/7 | Agentes de IA · Chatbots con IA (RAG) · WhatsApp Business con IA · Automatización de procesos |
| Escala tu operación | Software a medida y SaaS · Analítica y BI · Ciencia de datos · Soporte y correo corporativo |

Más el paquete **Solución Digital 360°**. Si cambias un servicio, cámbialo también en el schema `OfferCatalog`
y en las opciones del formulario (`servicio`).

## 🌐 Idiomas (v4.6)

| Versión | URL | `lang` | hreflang | Agradecimiento |
|---|---|---|---|---|
| Español (principal) | `https://kondorflow.com/` | `es-419` | `es` y `x-default` | `/thank-you` |
| Inglés | `https://kondorflow.com/en/` | `en` | `en` | `/en/thank-you.html` |
| Portugués (Brasil) | `https://kondorflow.com/pt/` | `pt-BR` | `pt` | `/pt/thank-you.html` |

- Las tres páginas se declaran entre sí con `<link rel="alternate" hreflang>` en el `<head>` y en `sitemap.xml`.
  **Si cambias o agregas una versión, actualiza los dos lugares en las tres páginas** (Google exige que sean recíprocos).
- No hay redirección automática por idioma del navegador: Google rastrea sin idioma y podría no ver las otras versiones.
  El visitante elige con el selector **EN · PT** de la barra (y en el menú del celular).
- En `/en/` y `/pt/` las imágenes y los íconos usan rutas `../` (están una carpeta más adentro).
- **Un texto cambia en tres lugares**: la página en español y sus dos traducciones. Lo mismo vale para la FAQ y los
  servicios, que además viven en el schema de cada página.
- El formulario de las tres versiones envía los mismos valores internos (`servicio` en español), así los emails
  y GA4 se leen igual; el asunto del email dice el idioma: `Nueva consulta desde kondorflow.com/en (inglés)`.
- Los mensajes de WhatsApp llegan en el idioma del visitante.

**Medición**

- GA4: cada página envía `content_group` = `es`, `en` o `pt` (dimensión **Grupo de contenido** en los informes).
- GA4: el selector dispara el evento `language_switch` con `event_label` = `origen_destino_lugar`
  (por ejemplo `es_en_nav`, `es_pt_menu`). Los demás eventos usan las mismas etiquetas en los tres idiomas.
- Search Console: en *Rendimiento*, filtrar por página que contiene `/en/` o `/pt/`.

## 🔖 Íconos y logo (v5.0)

- Los íconos del navegador y de Google, y el logo, se piden con `?v=3` (`favicon.ico?v=3`, `kondorlogo1.webp?v=3`, etc.),
  para que tomen la versión nueva (cobalto y lima).
  **Si se cambian otra vez, subir a `?v=4` en las 8 páginas**: Google pide que la dirección del favicon no cambie seguido.
- Google toma el favicon de la página de inicio. Tarda de días a semanas en actualizarlo; se acelera pidiendo la
  indexación de `https://kondorflow.com/` en Search Console (Inspección de URL).
- La imagen social lleva versión en el nombre cuando cambia (`og-image-es-v4.jpg`): WhatsApp y Facebook la guardan por dirección.
  Después de publicarla, pasar `https://kondorflow.com/` por el depurador de Facebook (Sharing Debugger) para refrescarla.

## 🎨 Sistema de diseño (v5 · tema oscuro)

Los colores están como variables en el `:root` de cada página. Negro = superficie · Cobalto = marca y profundidad · Lima = acción.

| Rol | Color | Uso |
|---|---|---|
| Midnight Black | `#030407` | Fondo de la página |
| Electric Cobalt Blue | `#1558C9` | Logo, banda de valores, llamado final, fichas de íconos, aros y resplandores |
| Acid Lime | `#D4FF24` | Botones y enlaces que llevan a contactar (texto negro encima), logo, foco e indicador "Disponible" |
| Azul hielo | `#8AACE4` | Cobalto + 50 % de blanco: etiquetas, enlaces y cursivas sobre negro (el cobalto puro no alcanza el contraste para texto) |
| Superficies | `#040B17` / `#061022` | Negro + 8 % y + 14 % de cobalto: secciones alternas y tarjetas |
| Texto | `#FFFFFF` / `#D7DBE1` / `#97A0AF` | Titulares / lectura / secundario |

- El cobalto **no** se usa para texto sobre negro (3,2:1): para eso está el azul hielo (8,9:1) o el lima (17,7:1).
- Efectos: curvas de nivel (una máscara SVG generada, variable `--topo`), barra de vidrio, resplandores cobalto y un único
  destello sobre la promesa del título al cargar. Nada queda en movimiento y todo respeta "reducir movimiento".
- Profundidad 3D de la portada (v5.1): con mouse o trackpad y desde 1280 px, el logo, el aro y las fichas se separan en capas
  y miran hacia el cursor mientras se mueve sobre el hero; al salir vuelven a quedar planas. Solo CSS y JavaScript del propio
  sitio, sin librerías. En celular, tableta y con "reducir movimiento", igual que antes. Variante en `--tilt` (CSS de la portada).
- Llamado final y proceso (v5.2): con mouse, las curvas de nivel del panel azul del final se desplazan y una luz sigue al
  cursor; la primera vez que aparecen los pasos del proceso, la línea que los une se dibuja y cada aro se enciende (en
  todos los dispositivos, una sola vez). Sin JavaScript o con "reducir movimiento", igual que antes.
- Paso activo (v5.3): con mouse sobre un paso del proceso, su número crece con un halo lima y, en la computadora, la línea se
  enciende desde el paso 1 hasta ese paso. Al salir vuelve a como estaba. En celular y con "reducir movimiento", igual que antes.
- El titular y el subtítulo de la portada **no llevan animación de entrada**: son el texto más grande de la primera pantalla
  (el LCP que mide Google) y tienen que pintarse en el primer cuadro. La etiqueta, los botones y las garantías sí entran con `rise`.
- `theme-color`, `color-scheme` y `site.webmanifest` van en negro `#030407`.

Tipografías: Plus Jakarta Sans (titulares, botones, etiquetas y logotipo), Inter (texto e interfaz) y Playfair Display en cursiva (palabra destacada de los titulares). Íconos: Lucide (licencia ISC).

## 🚀 Deploy en GitHub Pages

1. Sube todos los archivos a la raíz del repositorio (branch `main`)
2. **Settings → Pages → Branch: main → / (root)**
3. Con el archivo `CNAME` ya incluido, GitHub Pages conectará `kondorflow.com` automáticamente
4. Configura en tu DNS: registro `A` apuntando a las IPs de GitHub Pages, o `CNAME` a `tuusuario.github.io`

## 💳 Mercado Pago — URL de redirección

En el campo "¿A dónde quieres redirigir a tu cliente?" → **Pago aprobado**:
```
https://kondorflow.com/pago-exitoso.html
```

## 🔧 Personalización rápida

| Qué cambiar | Dónde buscar en index.html |
|---|---|
| Número de WhatsApp (todos los botones van a Uruguay) | Buscar `59892327235` |
| Email principal | Buscar `info@kondorflow.com` |
| Google Analytics | Buscar `G-J55EJNXZVR` |
| Redes sociales | Footer → comentario "Redes sociales" (añadir solo enlaces reales) |
| Logos de clientes | Generador: `clientes/build_logos.py` y la lista de clientes en `index.tpl.html` |
| Preguntas frecuentes | Cambiar la pregunta visible **y** la misma pregunta en el schema `FAQPage`, en las 3 versiones |
| Textos de la página | Cambiarlos en `index.html`, `en/index.html` y `pt/index.html` |

## ✅ Checklist

- [x] Logos reales de los clientes, con permiso (v5.8, 05/12/2026)
- [x] Uruguay antes que Perú, y España y Estados Unidos en la cobertura (v5.9, 08/12/2026)
- [ ] Añadir URLs reales de redes sociales en el footer
- [ ] Publicar una política de privacidad (el formulario recoge datos personales)
- [ ] Crear o completar el Perfil de Empresa de Google (Google Business Profile)
- [ ] Enviar `sitemap.xml` en Google Search Console (incluye `/en/` y `/pt/`)
- [ ] Pedir la indexación de `https://kondorflow.com/en/` y `https://kondorflow.com/pt/` (Inspección de URL)
- [ ] GA4: registrar `event_label` como dimensión personalizada y marcar los eventos clave
- [ ] En Mercado Pago configurar URL: `https://kondorflow.com/pago-exitoso.html`

## 📞 Contacto

- Teléfono y WhatsApp Uruguay: +598 92 327 235
- Teléfono Perú: +51 943 489 132
- Email: info@kondorflow.com
- Soporte: support@kondorflow.com
- Ventas: sales@kondorflow.com

---
*Kondorflow © 2025–2026 — HG Next Gen Solutions*
