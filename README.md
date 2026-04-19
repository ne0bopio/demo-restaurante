# Demo Restaurante

Plantilla de sitio web single-page para restaurante colombiano de comida callejera moderna.

**Demo en vivo:** [ne0bopio.github.io/demo-restaurante](https://ne0bopio.github.io/demo-restaurante/)

## Qué es

Una landing page de demostración construida por [NeoBop](https://neobop.io) para clientes del sector gastronómico hispano. Todo el contenido es placeholder editable — el cliente final personaliza el nombre, dirección, menú, fotos y conecta su propio Stripe.

## Lo que incluye

- **Hero 3D** — bandeja paisa modelada en Three.js (low-poly), gira sola, parallax con el cursor
- **Carta interactiva** — 9 platos en 3 grupos, click para agregar al carrito
- **Recibo térmico** con controles de cantidad +/− y cálculo de impuestos NJ en vivo
- **Pago con Stripe** — Payment Link en modo prueba (placeholder, swap por uno real)
- **Mapa custom** dibujado con CSS, sin API key
- **Divisor 3D** — estrella extruida que rota
- **Animaciones** — entrada del hero, marquee inclinado, count-up de stats, hover-tilt en recibo

## Stack

- HTML + CSS + JS vanilla, **sin frameworks ni build step**
- Three.js (r160) vía importmap para las escenas 3D
- Google Fonts (Anton, Bricolage Grotesque, Caveat, JetBrains Mono)
- Imágenes de Wikimedia Commons (placeholders)

## Estructura

```
demo-restaurante/
├── index.html          ← deliverable principal (~74KB)
├── brief.md           ← brief para el cliente (qué es, qué se cambia, costos)
├── design-spec.md     ← spec interna (tokens, componentes, motion)
├── images/            ← 9 fotos placeholder de Wikimedia Commons
└── README.md          ← este archivo
```

## Cómo correrlo localmente

Es un solo archivo HTML. Abrelo en el navegador:

```bash
open index.html
```

O con un server local para que el importmap de Three.js cargue sin issues de CORS:

```bash
python3 -m http.server 8000
# luego abrir http://localhost:8000/index.html
```

## Cómo personalizarlo

Ver [`brief.md`](./brief.md) para la lista completa de qué se edita y dónde. En resumen:

- **Nombre del restaurante:** buscar `Demo Restaurante` en `index.html`
- **Dirección, teléfono, email, horario:** sección `Visítanos` y footer
- **Platos:** los 9 `<article class="dish">` en la sección `La Carta`
- **Stripe Payment Link:** constante `STRIPE_PAYMENT_LINK` cerca del fin del archivo
- **Fotos:** reemplazar archivos en `images/` manteniendo los mismos nombres

## Performance

- ~74KB sin compresión, ~17KB gzip (sin contar imágenes y Three.js CDN)
- Sin dependencias de runtime instaladas (todo desde CDN)
- Lighthouse esperado: 95+ performance, 100 accessibility
- Respeta `prefers-reduced-motion` (3D y animaciones se desactivan)

## Licencia

Plantilla — uso libre para personalizar y desplegar. Las fotos del directorio `images/` provienen de [Wikimedia Commons](https://commons.wikimedia.org/) y se incluyen como placeholders; reemplazar por fotos del cliente real antes de producción.

---

Hecho por [NeoBop](https://neobop.io).
