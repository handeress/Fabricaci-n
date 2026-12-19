# Taller (apps Muebles y Fabricación)

Desde la versión 2.0 (19-dic-2026) **Muebles y Fabricación son la misma app, Taller**, con un solo código. El mismo `index.html`, `sw.js`, `subir.js`, `adjuntos.js` y `uso.js` va en los dos repos; solo cambia `config.js` (y el ícono y `manifest.json`):

- https://handeress.github.io/Muebles/ → abre filtrada en Muebles (`config.js`: filtro `muebles`).
- https://handeress.github.io/Fabricaci-n/ → abre filtrada en Fabricación (`config.js`: filtro `fabricacion`).

Así quedan dos íconos para entrar directo, sin mantener dos apps. Todo cambio se hace una vez y se copia a los dos repos (menos `config.js`).

## Datos (Bitacora-datos)

- Lee `muebles/<id>/mueble.json`, `fabricacion/<id>/item.json` (los escribe Claude) y `planos/indice.json` (app Planos).
- Cada ítem cuelga de un **elemento** de la obra (SUE-FOG…, catálogo en `elementos/<obra>.json`). En la pestaña Plano se ven primero los **planos vigentes de ese elemento en Planos** (siempre la última versión); los planos guardados dentro del ítem quedan abajo como copias.
- Escribe: `taller/marcas/<fuente>-<id>.json` (marcas), `taller/app/adjuntos.json` (fotos y docs) y `fabricacion/app/subidas.json` (Subir plano a un ítem de fabricación).

## Lo que hace

- **Corte:** lista para chulear por pieza: C cortada, K canteada (solo si tiene cantos), A armada; cada toque suma una hasta la cantidad. Avance por material, "Solo lo que falta" y los avisos ⚠ arriba, antes de cortar. Las marcas se guardan en el aparato y se suben solas (`taller/marcas`); en cada dato gana la marca más nueva, así que PC y celular quedan iguales.
- **3D con pieza ↔ visor:** 🧊 en una pieza abre el 3D y la resalta (botón "Solo esta" para aislarla); tocar una pieza en el 3D muestra su código, medida, cantos y "✓ Armada". El enlace es por el campo `codigo` de la parte del visor, o por nombre = código, o por medida de corte (±2 mm).
- **Etiquetas:** hojas adhesivas carta 3 × 10 (referencia 5160 / 8160, 66,7 × 25,4 mm): código grande, n/total, medida, nombre, obra, ítem y cantos. Filtro por material, "solo las no cortadas", empezar en la etiqueta N (para hojas ya usadas) y borde de prueba. Imprimir: Carta, márgenes Ninguno, escala 100 %.
- **¿Qué pieza es?:** dictar o escribir largo (o largo y ancho, o los tres) en mm o cm; busca en todos los muebles y piezas de fabricación de la obra.
- Herrajes y compras (chulear herrajes; optimización de barras con 3 mm por corte), proceso con chulos (sincronizados), fotos y docs, historial, Subir plano (fabricación).
- Atrás: pestaña → inicio del ítem → inicio → cierra. Instalar solo en el celular. `?demo` para probar sin datos.

## Versiones

- 2.1 (19/12/2026): una parte del 3D puede llevar varios códigos (`codigo: 'CAB 4,CAB 6,CAB 13'`, p. ej. un cajón armado): al tocarla muestra todas sus piezas.
- 2.0 (19/12/2026): Muebles + Fabricación en un solo código (Taller); por elemento y obra; planos vigentes desde Planos; lista de corte para chulear sincronizada; pieza ↔ 3D; etiquetas en hojas adhesivas; ¿Qué pieza es? en toda la obra.
- Antes: Muebles 1.0–1.6 y Fabricación 1.0–1.7 (apps separadas).
