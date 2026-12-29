# Calculadora de sueldo · Primeros Oficiales

App web liviana para estimar el bruto y el neto del mes que viene según la
escala salarial vigente (diciembre 2026). Funciona sin conexión y se instala en
el teléfono como acceso directo.

## Actualizar la escala

Los montos están al principio del `<script id="motor">` en `index.html`
(`CATEGORIAS` y `GENERALES`). Después de cambiarlos, subí `VERSION` en `sw.js`
para que los teléfonos descarguen la versión nueva.

## Publicar en Vercel

Proyecto estático, sin build. En Vercel: **Add New → Project**, importá el repo
y, si la app no está en la raíz, poné **Root Directory** en `calculadora-sueldo`.
Framework preset: **Other**. Cada push a la rama de producción se publica solo.

## Instalar en el iPhone

Abrí la URL en Safari → **Compartir → Agregar a pantalla de inicio**. Abrila una
vez con conexión; después funciona offline.

> Herramienta de referencia. Ante dudas, consultá a tu jefatura.
