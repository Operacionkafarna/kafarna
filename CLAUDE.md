# Contexto del proyecto

App de página única (HTML+JS, sin build ni framework) que calcula y visualiza el
presupuesto de Operación Kafarna 3.0: gastos por categoría, gráficos (Chart.js) y
liquidación de cuentas entre los dos participantes (Nacho y Carlos) — reparte a
medias la diferencia entre lo que ha pagado cada uno.

Librerías: Chart.js 4.4.0 (gráficos), SheetJS/xlsx (exportar/importar datos desde Excel).
Repo: github.com/Operacionkafarna/kafarna.git
Archivo principal: index.html (es el que está en producción/GitHub Pages).

## Tono
Español, directo y técnico. Sin relleno.

## Objetivo
Mantener el cálculo de presupuesto y liquidación correcto y el dashboard usable
desde el móvil en ruta.

## Estado del repo (cuidado al tocar)
Hay varios archivos HTML sueltos sin trackear en git que son copias de seguridad
manuales hechas antes de editar (`index - copia.html`, `index - copia (2).html`,
`index1.html`, `app.html`). NO son versiones alternativas activas — son backups.
`index.html` es la única fuente de verdad. Antes de proponer cambios grandes,
confirma que estás editando `index.html` y no una de las copias.

## Evitar
- Editar cualquier archivo que no sea index.html
- Añadir un framework o build step — se mantiene como página única a propósito
- Cambiar la lógica de calcLiquidacion() sin confirmar el criterio con el usuario
