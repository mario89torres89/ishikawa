# Análisis y Diseño de Arquitectura — Generador de Cotizaciones para Mueblería

## 1. Contexto y objetivo

Aplicación web para que un **vendedor de mueblería** arme cotizaciones:

1. Selecciona una **categoría de mueble** (ej. Salas, Comedores, Recámaras, Closets, Oficina).
2. El sistema muestra los **modelos** de esa categoría con **fotografías, características y precio**.
3. El vendedor selecciona uno o varios modelos (con cantidad, color/acabado, medidas opcionales).
4. El sistema arma una **cotización** con subtotal, impuestos, descuentos y total.
5. Se genera e imprime un **PDF con formato corporativo** (logo, datos del cliente, vendedor, vigencia, condiciones).

## 2. Requerimientos

### Funcionales
- RF1: Login de vendedor (control de quién cotiza).
- RF2: Catálogo de categorías de mueble.
- RF3: Listado de modelos por categoría con foto(s), ficha técnica (medidas, material, colores/acabados disponibles) y precio.
- RF4: Buscador/filtro de modelos (por nombre, material, rango de precio).
- RF5: Carrito de cotización — agregar/quitar modelos, cantidad, acabado elegido, precio unitario editable dentro de un rango (con permiso), notas por partida.
- RF6: Captura de datos del cliente (nombre, teléfono, dirección, vendedor asignado, fecha, vigencia de la cotización).
- RF7: Cálculo automático de subtotal, descuentos, IVA y total.
- RF8: Generación de PDF con plantilla corporativa (logo, colores de marca, folio consecutivo, fotos de los muebles seleccionados, tabla de partidas, totales, condiciones comerciales, firma).
- RF9: Historial de cotizaciones por vendedor/cliente, con posibilidad de reimprimir o duplicar.
- RF10 (opcional v2): Envío del PDF por correo/WhatsApp directamente desde la app.

### No funcionales
- Responsive (tablet/laptop en piso de venta).
- Tiempo de generación del PDF < 3s.
- Catálogo administrable sin tocar código (panel admin o CMS).
- Multi-sucursal / multi-vendedor con roles (vendedor, gerente, admin catálogo).
- Auditable: quién generó qué cotización y cuándo.
- Imágenes optimizadas (lazy-load, CDN).

## 3. Arquitectura propuesta (alto nivel)

```
┌─────────────────────────────┐
│        Cliente (Browser)     │
│  SPA: React/Vue + Tailwind   │
│  Estado: carrito de cotización│
└───────────────┬──────────────┘
                 │ HTTPS / REST o GraphQL
┌───────────────▼──────────────┐
│         API Backend           │
│  (Node/NestJS o Django/FastAPI)│
│  - Auth (JWT)                 │
│  - Módulo Catálogo             │
│  - Módulo Cotizaciones         │
│  - Módulo PDF (servicio)       │
└───────┬───────────────┬───────┘
        │               │
┌───────▼──────┐  ┌─────▼───────────┐
│ Base de datos │  │ Almacenamiento   │
│ PostgreSQL    │  │ objetos (S3 /    │
│               │  │ Cloud Storage)   │
│               │  │ → fotos muebles  │
│               │  │ → PDFs generados │
└───────────────┘  └──────────────────┘
```

**Generación de PDF**: dos opciones viables:
- **Cliente**: renderizar la cotización en un componente HTML "imprimible" (como ya existe el patrón `@media print` + `window.print()` en este repo) y exportar con `jsPDF`/`html2canvas`, o usar `window.print()` → "Guardar como PDF". Simple, sin backend adicional, pero menos control de formato fino y de folio/consecutivo seguro.
- **Servidor** (recomendado para uso corporativo): endpoint `POST /cotizaciones/:id/pdf` que renderiza una plantilla (Handlebars/EJS o React a HTML) con **Puppeteer** (o `pdf-lib`) y devuelve el binario, guardándolo también en el storage para el historial. Da control total del formato corporativo, folios y no depende del navegador del usuario.

Recomendación: servidor, porque "formato corporativo" + trazabilidad (folio, historial) exige consistencia que el cliente no garantiza.

## 4. Modelo de datos (simplificado)

```
Categoria (id, nombre, orden, icono)

Modelo (id, categoria_id, nombre, descripcion, material, medidas,
        precio_base, activo)

ModeloImagen (id, modelo_id, url, orden)

ModeloAcabado (id, modelo_id, nombre_acabado, imagen_url, costo_extra)

Vendedor (id, nombre, email, sucursal_id, rol)

Cliente (id, nombre, telefono, email, direccion)

Cotizacion (id, folio, vendedor_id, cliente_id, fecha, vigencia_dias,
            subtotal, descuento, iva, total, estatus, pdf_url)

CotizacionItem (id, cotizacion_id, modelo_id, acabado_id, cantidad,
                precio_unitario, notas)
```

## 5. Flujo principal (UX)

1. Vendedor entra → selecciona **Categoría** (grid de tarjetas con ícono/foto).
2. Vista de **Modelos** de esa categoría: tarjetas con foto principal, nombre, precio desde, botón "Ver detalle" y "Agregar a cotización".
3. Detalle de modelo: galería de fotos, ficha técnica, selector de acabado/color, cantidad → "Agregar".
4. Panel lateral/flotante de **Cotización en curso** (como un carrito) con el resumen de partidas, editable.
5. Botón **Generar Cotización**: captura datos de cliente y condiciones → confirma.
6. Sistema arma el PDF corporativo y ofrece: **Ver PDF / Descargar / Imprimir / Enviar**.
7. Cotización queda guardada en el **historial** del vendedor.

## 6. Stack recomendado

- **Frontend**: React + Vite + TailwindCSS (o Vue 3) — SPA ligera, ideal para catálogo con filtros e imágenes.
- **Backend**: Node.js + NestJS (o FastAPI si el equipo prefiere Python) — API REST, autenticación JWT, generación de PDF con Puppeteer.
- **Base de datos**: PostgreSQL (relaciones catálogo/cotización claras).
- **Storage**: S3-compatible (fotos de muebles y PDFs generados).
- **Autenticación**: JWT + roles (vendedor, gerente, admin).
- **Panel admin de catálogo**: CRUD simple (puede ser parte del mismo backend con un frontend admin, o un headless CMS como Strapi si se quiere ceder la carga de mantenimiento del catálogo a alguien no técnico).

## 7. Siguientes pasos sugeridos

1. Validar el modelo de datos con el catálogo real (categorías, atributos por tipo de mueble — un clóset no tiene los mismos campos que un sillón).
2. Definir la plantilla del PDF corporativo (logo, paleta de marca, textos legales/condiciones) con diseño/mercadotecnia.
3. Prototipar la pantalla de catálogo + carrito (Figma o directo en código) para validar UX con vendedores.
4. Decidir generación de PDF cliente vs. servidor según infraestructura disponible.
