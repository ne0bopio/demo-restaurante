# Demo Restaurante — Brief para el Cliente

**Vertical:** Restaurante colombiano de comida callejera moderna
**Audiencia:** Hispanohablantes en NJ/NYC (20–45 años)
**Idioma:** Español, sin toggle a inglés
**Precio del paquete:** $1,000 USD (sitio + integración de pago)
**Estado:** Demo lista para mostrar — todo el contenido es placeholder editable

---

## ¿Qué estás viendo?

Una página de aterrizaje (single-page) con scroll continuo, diseñada para verse premium en celular y desktop. **Cinco bloques principales** — el flujo va directo de la presentación a la orden:

1. **Nav flotante** — pill oscura con blur, anclas a las secciones, CTA amarilla "Pedí Online"
2. **Hero** — titular gigante en Anton ("Comida callejera, en tu barrio."), CTAs, prueba social (avatares + 4.8 estrellas), y a la derecha una **ilustración SVG de una bandeja paisa** con stickers flotantes (mostaza, rojo, azul). 4 datos de la casa al pie del hero (horario, delivery, arepas al día, coordenadas).
3. **Marquee amarilla inclinada** — banda con `MASA · CARNE · FUEGO · SABOR · BOGOTÁ` rotada -1.2°, animación infinita.
4. **La Carta** — 9 platos en 3 grupos (Arepas, Empanadas, Especiales). Cada plato es **clickeable y se agrega al carrito de la sección Pedir**.
5. **Pedí Ahora** — recibo térmico tipo papel (con bordes perforados, código de barras y rotación leve), controles +/− por ítem, impuesto de NJ calculado en vivo, botón amarillo de pago con Stripe.
6. **Visítanos** — tarjeta de info con pill verde "Abierto ahora", dirección/horario/teléfono/email + **mapa oscuro dibujado a mano** (calles, manzanas, brújula, pin con animación de pulse).
7. **Footer** — wordmark gigante "Demo Restaurante." en Anton, columnas de navegación/social/contacto, chip rojo "Sitio de demostración".

---

## Lo nuevo de esta versión (vs. demo anterior)

- **Hero ilustrado**: bandeja paisa dibujada en SVG (no fotos, no 3D). Iconográfico, escalable a cualquier tamaño, peso ínfimo.
- **Carrito interactivo**: el cliente del cliente puede ajustar cantidades en el recibo, ver el subtotal/impuesto/total actualizar al instante, y pagar — con la posibilidad de agregar más platos directamente desde la carta.
- **Mapa custom**: nada de iframe de Google. Mapa estilizado en colores de marca, con pin pulsante.
- **Recibo térmico**: el bloque de pago se ve como un recibo real impreso, no como un formulario web.
- **Sin "Historia"**: sacamos esa sección. Los visitantes llegan a la carta y al pago sin distracciones.

---

## ¿Qué hay que cambiar para hacerlo real?

Todo es texto editable directamente en `index.html`:

| Sección | Qué cambiar | Dónde está en el código |
|---|---|---|
| Nombre | "Demo Restaurante" → nombre real | Buscar `Demo Restaurante` (nav, hero footer, recibo, mapa pin label, footer wordmark, footer copyright) |
| Dirección | 612 Palisade Ave, Union City, NJ 07087 | Recibo (r-head .addr), Visítanos (.info-card), Footer |
| Teléfono | +1 (201) 555 — 0142 | Visítanos + Footer |
| Email | hola@demorestaurante.co | Visítanos + Footer |
| Horario | 11AM–11PM | Hero foot + Visítanos + Status pill |
| Coordenadas | 40.74°N / 74.03°W | Hero foot + map corner |
| Stickers del hero | "100% Masa fresca" / "Bogotá 2.600m" / "Reina Pepiada" | `.sticker.stk-1/2/3` |
| Platos | 9 platos placeholder | `<article class="dish">` — `data-id`, `data-price`, nombre, descripción, precio |
| Tags de plato | "Más pedida", "La bandera" | `.dish-tag` |
| Ilustración del hero | SVG bandeja paisa | Bloque `<svg class="dish-svg">` — pueden cambiar a otra ilustración o foto real |
| Mapa | Posiciones fijas placeholder de calles/edificios | `.map-road .rd1-4`, `.map-block .mb1-5` |

---

## Pago con Stripe — cómo se conecta

El botón "Pagar $X.XX con Stripe" usa **Stripe Payment Links** — la integración más simple posible:

1. Entrá a tu dashboard de Stripe (test mode primero):
   `https://dashboard.stripe.com/test/payment-links`
2. Creá un Payment Link nuevo:
   - Producto: "Pedido Demo Restaurante"
   - Precio fijo (o "customer chooses what to pay" si querés que matchee el total dinámico)
   - Aceptar tarjetas + Apple Pay + Google Pay (default)
3. Copiá el URL que te genera (será algo como `https://buy.stripe.com/test_aBcD123...`)
4. En `index.html`, buscá la constante `STRIPE_PAYMENT_LINK` (cerca del fin del archivo) y reemplazá el placeholder.
5. Cuando estés listo para producción: repetí el proceso en modo live (sin "test/" en el URL del dashboard) y cambiá el link.

**Nota sobre el total dinámico:** el carrito recalcula el total en vivo, pero Stripe Payment Links cobra el monto del Payment Link (no el del carrito). Para hacer match perfecto, lo más limpio es:
- **Opción A (rápida, $0 de dev extra):** crear un Payment Link de monto variable y dejar que el cliente confirme el total mostrado.
- **Opción B (más profesional, dev extra):** moverse a Stripe Checkout Sessions con backend mínimo. Esto se cotiza aparte, ~$300–600 según volumen.

---

## Fotos — recomendación

Las fotos están como **placeholders rayados con etiqueta monoespaciada** (`IMG — arepa_huevo.jpg`). Para producción:

1. **Sesión de fotos profesional** del menú (~$300–600 en NJ) o
2. **Fotos AI-generadas** específicas del estilo (top-down, fondo oscuro, color saturado) — podemos cotizar.

El layout está pensado para fotos en **proporción 4:3 horizontal** para los platos. La ilustración del hero puede quedarse o reemplazarse con una foto cinematográfica del plato estrella.

---

## Tipografía

- **Anton** — títulos y números grandes (display)
- **Bricolage Grotesque** — cuerpo de texto (legibilidad y carácter)
- **Caveat** — toques manuscritos (no usado en esta versión, disponible si querés agregar acentos)
- **JetBrains Mono** — labels técnicos, etiquetas, recibo

Todas son fuentes gratuitas de Google Fonts. Sin licencias adicionales.

## Paleta — Modern Bogotá Street Food

- Fondo: charcoal casi negro (#0B0B10)
- Texto: warm off-white (#F5F2EA) — no blanco puro, da feeling de impresión
- Amarillo Colombia (suavizado): #FFD24A — acento primario
- Rojo Colombia (suavizado): #E63946 — acento secundario
- Azul Colombia (sparing): #1D3FB8 — solo en la barrita superior y un sticker

---

## Lo que NO está incluido en el ticket de $1,000

- Sesión de fotos profesional
- Setup completo de Stripe (cuenta, fiscalización, integración bancaria)
- Carrito multi-producto con Stripe Checkout dinámico (Opción B arriba)
- Sistema de reservas
- CMS editable (el cliente edita directo en HTML o pide un cambio)
- SEO técnico avanzado / Search Console / Analytics dashboards
- Hosting (recomendado: Vercel free tier o Netlify free tier)
- Email transaccional (recibos, confirmaciones)
- Mapa real de Google Maps con calles editables (el actual es decorativo, no navegable)

Todos estos se cotizan por separado.

---

## Performance

- Una sola página HTML, ~52KB sin compresión, ~13KB gzip
- Cero frameworks, cero build step, cero dependencias de runtime más allá de Google Fonts
- Carrito implementado en vanilla JS (~80 líneas)
- Lighthouse score esperado: 95+ en performance, 100 en best practices, 100 en accessibility

## Accesibilidad

- Contraste WCAG AA en todo el texto
- Navegación por teclado completa
- Respeta `prefers-reduced-motion` (animaciones se desactivan)
- Etiquetas ARIA en navegación principal y elementos decorativos
- Labels de cantidad accesibles ("menos" / "más" en los controles del recibo)

---

**Próximo paso:** revisá el demo en celular y desktop. Si te gusta, agendamos 30 min para personalizar el contenido (nombre, dirección, platos, fotos) y conectar el Stripe real.
