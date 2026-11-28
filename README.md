# Excel maestro para maniobras de descarga

Proyecto de Excel para registrar maniobras de descarga, trabajadores, pagos pendientes y pagos realizados.

## Archivos

- `archivos/EJEMPLO LOBA - limpio para usar.xlsx`: el Excel automatizado, en limpio y listo para empezar a capturar datos reales. Es el archivo que en mis notas llamo "automatizado".
- `archivos/EJEMPLO LOBA - version con datos de prueba.xlsx`: el mismo Excel automatizado, pero con los datos de ejemplo originales para revisar como funciona.
- `resumen_requisitos_automatizacion_excel.md`: notas de lo que pidio el cliente y como se resolvio.
- `tutorial_uso_excel_maniobras.mp4`: video corto que explica donde capturar la maniobra y como revisar pendientes/resumen/ficha.
- `tutorial_uso_excel_maniobras_con_capturas.mp4`: version del tutorial usando capturas reales del archivo Excel.

Los archivos originales que me paso el cliente (el PDF de la ficha, la imagen del resumen, los audios y el EJEMPLO LOBA.xlsx original) no están en el repo; solo quedan estas notas y los dos Excel de arriba.

## Que hace el Excel

- Permite editar productos y tarifas.
- Permite editar trabajadores.
- Registra maniobras de descarga.
- Calcula total por maniobra.
- Controla pagos por trabajador.
- Permite marcar pagos como `Si` o `No` en la columna `Pagado?`.
- Muestra pendientes por trabajador.
- Muestra resumen de pagos por rango de fechas.
- Genera una ficha imprimible para firma.

## Uso recomendado

1. Abrir `EJEMPLO LOBA - limpio para usar.xlsx`.
2. Actualizar la hoja `Criterios` con productos y tarifas reales.
3. Actualizar la hoja `Trabajadores` con la lista real.
4. Capturar cada descarga en `Maniobras`.
5. Capturar los trabajadores de cada maniobra en `Detalle_Pagos`.
6. Marcar `Pagado?` como `Si` o `No`.
7. Revisar `Pendientes`, `Resumen` y `Ficha`.

La version con datos de prueba solo sirve para mostrar el funcionamiento.
