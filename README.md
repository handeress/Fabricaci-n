# Fabricación

App para consultar en el taller lo que se fabrica y no es mueble de aglomerado: estructuras en madera, metal, prefabricados en concreto y piezas mixtas.

- App: https://handeress.github.io/Fabricaci-n/ (código público, sin datos).
- Datos: repo privado `handeress/Bitacora-datos`, carpeta `fabricacion/` (`indice.json` + `<id>/item.json`). Los escribe Claude; lo que se sube desde la app va aparte en `fabricacion/app/` (solo lo escribe la app) y se aplica al abrir el ítem.
- Llave: la de la Bitácora (la toma sola en el mismo navegador) o pegada en Ajustes.

## Pestañas

Resumen (nota, revisiones ⚠, proceso con marcas), Piezas por material, Corte y compras (optimización de barras con 3 mm por corte, áreas de lámina, compras), Plano, 3D, Taller (identificar pieza dictando el largo) e Historial.

## item.json

`id, nombre, proyecto, proyectoNombre, tipo, estado ('por diseñar' | 'borrador' | 'diseñado' | 'en fabricación' | 'terminado'), nota, unidad:'mm', barras:{material: largo de barra}, piezas:[{codigo, nombre, material, largo, ancho, esp, cant, detalle?, revisar?}], materiales:[{nombre, cant, und, nota?}], herrajes, herrajesNota, procesos:[{texto}], planos:[{titulo, lo, hi}], visor, docs:[{titulo,url}], revisiones:[{texto,fecha}], historial:[{fecha,tipo,texto}], actualizado`.

Al cambiar un ítem desde el chat: se edita su item.json, se agrega una línea al historial (creado, cambio, corte, plano, evento, revision), se actualiza `actualizado` y la fila del índice.

## Versiones

- 1.0 (22/11/2026): torre del calentador, tapas de cajas, piezas de la fogata, closet en paneles de Fontanar y 4 ítems por diseñar.

- 1.2 (23-nov-2026): botón Instalar en el celular; atrás va de subpágina a la página inicial del elemento, luego al inicio y luego cierra la app.

- 1.3 (23-nov-2026): recuerda el elemento y la pestaña al recargar (12 h); el 3D guarda su vista (cámara, filtros, corte, separación, abierto) y se recarga solo si el celular lo borra al cambiar de app.
- 1.4 (03/12/2026): botón ⬆ Subir plano (inicio, pestaña Plano o Resumen): PDF o fotos a un ítem (reemplaza o se agrega) o crea un ítem nuevo en borrador; deja línea en el historial. Escribe solo en `fabricacion/app/` con la llave de la Bitácora, en un commit; si otro aparato sube al tiempo, reintenta sin pisar. pdf.js (jsDelivr) solo al subir.
- 1.5 (03/12/2026): pestaña Imágenes y docs (con conteo) y botón 📎 en Resumen: fotos del taller, cotizaciones, fichas, DWG… por ítem. Arriba quedan los documentos del diseño que pone Claude (`docs`). Lista en `fabricacion/app/adjuntos.json` (`el: 'item:<id>'`, mismo formato que Cuadros), archivos en `fabricacion/app/adjuntos/<id>/`. Código común en `adjuntos.js`.
- 1.6 (03/12/2026): adjuntos.js con atributos propios; mismo archivo en Cuadros, Planos y Muebles.
- 1.7 (17/12/2026): uso.js 2.0 (diagnóstico, sin contenido): archivos que no cargan con su código, cargas lentas, ítems abiertos por código, avisos mostrados, errores, pantallas y versión por equipo. Sube a Bitacora-datos/uso/fabricacion/ con la llave de la Bitácora; lo lee herramientas/diagnostico.py.
