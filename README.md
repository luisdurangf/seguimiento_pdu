# SIG-PDU · Seguimiento al Plan de Desarrollo Universitario 2020-2030

Prototipo educativo de aplicativo web para registrar, validar y consolidar el seguimiento al Plan de Desarrollo Universitario (PDU) 2020-2030 "Unimagdalena Comprometida" de la Universidad del Magdalena.

**Ver en línea:** https://luisdurangf.github.io/seguimiento_pdu/

> ⚠️ **Prototipo educativo · algorética.** El aplicativo funciona solo con **datos ficticios de prueba**. La estructura del PDU (compromisos, prioridades, iniciativas e indicadores) se usa como referencia, pero las líneas base, metas, mediciones, ponderaciones, reportes, usuarios y evidencias son supuestos. No registre información real, personal ni confidencial.

## Problema que atiende

El seguimiento al PDU exige recopilar periódicamente lo que reportan las distintas unidades, registrarlo en una matriz, calcular el avance y la contribución a las metas, validar las evidencias, consultar soportes en varios repositorios y elaborar los informes. Hecho por pasos separados, el proceso consume mucho tiempo y dificulta la trazabilidad.

SIG-PDU reúne ese flujo en un solo lugar y conecta a las **unidades responsables** (vicerrectorías, decanaturas, direcciones) con la **Oficina Asesora de Planeación (OAP)**.

## Funcionalidades

- **Inicio por perfil:** cada usuario ve lo que tiene pendiente hoy (por reportar, devueltos, por revisar, validados) con accesos directos.
- **Registro guiado en 5 pasos:** indicador, medición, descripción, evidencias y envío, con el periodo, la vigencia y la fecha de corte siempre visibles.
- **Periodos definidos por la OAP:** la OAP abre los periodos de reporte; las vigencias anteriores (2022–2025) pueden abrirse para reportes extemporáneos o ajustes.
- **Modo móvil e instalable:** barra de navegación inferior, vistas en tarjetas y aplicación web instalable (PWA) con el escudo de la Universidad como ícono; funciona sin conexión después de la primera carga.
- **Ayudas integradas:** recorrido guiado, explicaciones ⓘ en los términos técnicos y línea de estado de cada caso.
- **Validación previa automática** antes del envío: formato del dato, tipo de acumulación, variaciones atípicas y presencia de soportes.
- **Bandeja de validación de la OAP:** lista de chequeo de evidencias, observaciones, validación (con ajuste si aplica) o devolución a la unidad.
- **Trazabilidad completa** de cada caso: quién hizo qué y cuándo.
- **Tablero** con avance global, avance por compromiso, contribución, semáforo y flujo de reporte por dependencia.
- **Matriz de seguimiento** de los 195 indicadores y **repositorio centralizado de evidencias**.
- **Ficha PDF estandarizada por caso** y **informe consolidado PDF** con el formato del informe institucional de seguimiento.
- **Matriz de evaluación actualizada en Excel (.xlsx)** con fórmulas que se recalculan.
- **Parámetros:** periodos de seguimiento y ponderaciones editables.
- **Respaldo** de datos en JSON (exportar e importar).

## Metodología de cálculo

| Nivel | Cálculo |
|---|---|
| Indicador | Medición vigente ÷ meta 2030, con tope de 100%. Indicadores que buscan disminuir: (línea base − medición) ÷ (línea base − meta). |
| Prioridad | Promedio simple de sus indicadores. |
| Compromiso | Σ (avance de la prioridad × ponderación de la prioridad). |
| Plan | Σ (avance del compromiso × ponderación del compromiso). |
| Contribución | Avance del indicador × su peso efectivo en el Plan. |
| Avance esperado | (vigencia − 2021) ÷ 10. |

Solo cuentan las mediciones **validadas** por la OAP.

## Cómo usarlo

1. Abra el sitio publicado o descargue `index.html` y ábralo en el navegador. No requiere instalación ni conexión a internet.
2. Use el selector **Perfil de prueba** de la barra superior para actuar como una unidad responsable o como la OAP.
3. Prueba rápida:
   1. Como unidad, registre un avance con una evidencia y envíelo.
   2. Cambie al perfil de la OAP, abra la bandeja, inicie la revisión y valide.
   3. Revise el tablero y la matriz, y descargue la ficha PDF, el informe y el Excel.

## Aspectos técnicos

- Un solo archivo HTML autocontenido (HTML, CSS y JavaScript), sin librerías ni servicios externos.
- Archivos de la aplicación instalable: `manifest.webmanifest`, `sw.js` (funcionamiento sin conexión) e íconos `icon-*.png`. El `index.html` también funciona solo si se abre sin ellos.
- Los datos se guardan en el `localStorage` del navegador.
- Los PDF y el Excel se generan dentro del navegador.
- Interfaz responsiva para computador y celular.
- Los archivos de evidencia **no se cargan**: el navegador solo registra su nombre, tamaño y huella SHA-256.

## Uso responsable

Este repositorio es un ejercicio académico. Una versión productiva requeriría autenticación institucional, control de acceso por rol, almacenamiento seguro de evidencias, copias de respaldo y cumplimiento de la normativa de protección de datos personales (Ley 1581 de 2012). Las decisiones institucionales deben basarse en la matriz oficial y en los informes aprobados por la Oficina Asesora de Planeación.
