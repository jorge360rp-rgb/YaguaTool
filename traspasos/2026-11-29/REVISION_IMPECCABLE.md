# Revisión Impeccable de YaguaTool 3.1.4

Revisión de propuestas, 16 de noviembre de 2026. No se ha modificado la interfaz, el motor, los presets ni el ZIP original. Objetivo: `revision-3.1.4/Extension/YaguaTool/index.html`. Modo Operate: herramienta de trabajo integrada en After Effects. Dos evaluaciones independientes autorizadas por el usuario: diseño y comprobación técnica.

## Dictamen

24/40, valoración heurística provisional basada en código y capturas incluidas. La identidad de herramienta de motion está bien resuelta mediante previews, controles numéricos, fases IN/OUT y agrupación. La mejora debe concentrarse en precisión, lectura y eficiencia, conservando su aspecto actual. No se ha establecido ningún problema P0 o P1 con esta evidencia.

Fortalezas: separación entre preview e inspector, paleta oscura coherente con AE, controles precisos, restablecimiento, búsqueda con gestión de foco, adaptación de columnas, foco visible y soporte de movimiento reducido. Se deben preservar las operaciones nativas y los grupos de deshacer.

## Prioridades propuestas

1. **P2 — Reducir la altura previa al trabajo.** En la captura Motion-Lab de 1100×800, el editor de preset comienza aproximadamente a 590px del borde superior, después de cabecera, título, subtítulo, selector, texto y familias. Proponer título de 20–24px, separación de secciones de 12–16px y cabecera de unos 52–56px en paneles estrechos o bajos. Estos valores son una propuesta para validar, no mediciones del panel actual. Fuentes: `css/studio.css:53`, `css/yagua-3.1.4.css:5`, `:12`, `:27`; `js/main.js:1325`. Comando: `$impeccable layout`.

2. **P2 — Recuperar legibilidad funcional.** Hay texto de controles de 9–10px y ayudas que pasan de 12px a 11px bajo 480px. Conservar ayudas y etiquetas a 12px como mínimo de diseño propuesto, 13px donde quepa y línea 1.45–1.55. Ganar espacio en encabezados antes de reducir letras. No se afirma una infracción WCAG por tamaño ni un contraste medido. Fuentes: `css/studio.css:92`, `:125`, `:181`; `css/yagua-3.1.4.css:79`, `:85`. Comando: `$impeccable typeset`.

3. **P2 — Destacar y acercar Aplicar.** La selección azul de pestañas compite con las acciones principales; aplicar queda después de controles que requieren desplazamiento. Reservar un tratamiento primario inequívoco y estudiar una fila accesible junto al inspector, conservando handlers, validaciones y deshacer. Si se hace fija, comprobar que no tapa contenido a 260px. Fuentes: `js/main.js:1293`; `css/studio.css:110`; `css/yagua-3.1.4.css:118`. Comando: `$impeccable shape`.

4. **P2 — Conservar contexto en panel estrecho y facilitar la navegación.** `#ctx` se oculta bajo 720px y la barra contraída requiere reconocer muchos iconos. Proponer estado compacto de AE/demo, control de expansión más explícito y etiquetas cuando el espacio lo permita, respetando la preferencia del usuario. Ya existen nombres accesibles y tooltips: no se deben presentar como ausentes. Fuentes: `css/yagua-3.1.4.css:7`, `:10`, `:18`, `:44`; `index.html:28`; `js/main.js:1339`. Comandos: `$impeccable adapt` y `$impeccable clarify`.

5. **P2 — Completar el teclado del visor de referencias.** La miniatura es un `div` con clic; el diálogo no muestra en el código revisado transferencia/restauración de foco, cierre con Escape, confinamiento del foco o botón de cierre visible. Usar botón para abrir, cierre explícito y soporte de teclado. Esto conserva su función, pero requiere un ajuste de interacción que debe aprobarse aparte si el alcance se limita a CSS. La búsqueda sí tiene gestión de teclado y no comparte este hallazgo. Fuentes: `js/main.js:1058`, `:1371`; `index.html:41`; comparación `js/yagua-3.1.4.js:50`. Comando: `$impeccable harden`.

## Evaluación heurística

| Heurística | Puntuación provisional |
|---|---:|
| Visibilidad del estado | 2/4 |
| Correspondencia con el trabajo real | 3/4 |
| Control y libertad | 3/4 |
| Consistencia | 3/4 |
| Prevención de errores | 3/4 |
| Reconocimiento frente a memoria | 2/4 |
| Flexibilidad y eficiencia | 2/4 |
| Diseño minimalista | 2/4 |
| Recuperación de errores | 2/4 |
| Ayuda y documentación | 2/4 |
| Total | 24/40 |

No equivale a una prueba de uso dentro de AE. Carga cognitiva moderada: jerarquía inicial larga y reconocimiento de iconos; agrupación y revelado progresivo ayudan. Un usuario experto necesita menos desplazamiento entre ajustar y aplicar; uno nuevo necesita distinguir navegación y modos; uno con baja visión necesita texto funcional más legible. El orden real de foco, zoom y anuncios de lector de pantalla requieren comprobación interactiva.

## Evidencia técnica

Motor detector Impeccable 0.1.25 ejecutado: 11 hallazgos, 10 warnings y 1 advisory; salida de proceso 1. Reglas: undersized-ui-text 3, ai-color-palette 1, gradient-text 1, marquee 3, dark-glow 1, radial-halo 1, codex-grid-background 1. Las ubicaciones del detector fueron index.html:0; las referencias anteriores proceden de inspección manual.

Los tres avisos marquee corresponden a luces de previews (`css/style.css:500` y `:526`), no a texto desplazándose. Gradientes, halos y rejillas pueden ser contenido legítimo de una herramienta de motion; no se propone quitarlos automáticamente. Los controles de sincronización detectados están inicialmente ocultos. No se han medido contrastes ni geometría actual en navegador.

Se revisaron capturas Motion-Lab, Glass-text, Grid-Pro-responsive y Close-260, entre otras. Coinciden estructuralmente con el rail de 48px, la cabecera de 72px y los estilos finales. Algunas capturas preceden en minutos al último CSS; sirven para estructura, no como garantía de identidad exacta. Las validaciones incluidas son históricas y no se presentan como pruebas ejecutadas ahora.

## Decisiones pendientes

- Prioridad: tipografía y espaciado primero; o incluir también jerarquía de Aplicar y estado compacto.
- Alcance: ajustes visuales únicamente; o incorporar además el soporte de teclado del visor sin cambiar motores ni presets.

Tras las mejoras aprobadas: `$impeccable polish` y una nueva revisión visual dentro del panel real de AE.

