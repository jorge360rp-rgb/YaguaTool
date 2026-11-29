Nota sobre esta copia en GitHub: las rutas de archivos del resumen se refieren a la carpeta local de traspaso. El código y los paquetes históricos están en el árbol del repositorio heredado por esta rama; el historial de conversación completo solo se incluye en la carpeta local.

# Traspaso de YaguaTool a otra cuenta

Fecha de preparación: 29 de noviembre de 2026. Este paquete permite continuar YaguaTool sin depender del historial de la cuenta anterior. Contiene código, paquetes de instalación, documentación y la revisión visual. La siguiente tarea aprobada es mejorar visualmente «Aplicar», la navegación y el estado de conexión, conservando su funcionamiento.

## Qué es el proyecto

YaguaTool es una extensión CEP para Adobe After Effects, con una interfaz HTML/CSS/JavaScript y un host ExtendScript JSX. Reúne herramientas de texto, Motion Lab, biblioteca AEP, Complex Text, Carrousel, Grid Pro, movimiento, fondos, curvas, herramientas, recursos guardados, retícula y ajustes.

Motion Lab incluye 33 presets repartidos en Echo, Apple Style, Demo Reel y Ghost. El objetivo histórico es reproducir las animaciones de referencia de Qwix y trasladarlas a composiciones y controles nativos de After Effects. La referencia es https://qwixplugin.com/presets. La igualdad de píxeles y el comportamiento final en AE requieren validación en Adobe; no deben deducirse de pruebas de API simulada.

## Versiones y estado real

| Versión | Situación en este traspaso |
|---|---|
| 3.1.4 | ZIP local original y copia extraída completa en `Proyecto_3.1.4`. Es la base que se revisó visualmente en este chat. |
| 3.1.4.1 | ZIP descargado del repositorio del proyecto y README original en `Version_3.1.4.1`. Recupera el motor 3.1.4 y corrige sincronización y textos nativos. |
| Cambios visuales aprobados | Pendientes de implementar. No existe aquí una nueva versión con esos cambios. |

La 3.1.4.1 conserva el motor y controles de 3.1.4, elimina las consultas periódicas a AE y los grupos de deshacer en lecturas, usa sincronización manual mediante «Sincronizar Motion Lab» y regenera los 33 originales nativos con el texto «Yaguano». Los controles Global siguen usando expresiones nativas. No incorpora las optimizaciones 3.1.5 ni el modo experimental 3.1.6. Instalarla no reescribe composiciones anteriores.

Antes de editar, conviene extraer la 3.1.4.1 en una nueva carpeta de trabajo y contrastar sus estilos con la 3.1.4 revisada. La revisión de este chat no demuestra que cada detalle visual de 3.1.4.1 sea idéntico. No sobrescribir la base sin comparar ni recuperar versiones experimentales por accidente.

## Decisión vigente del usuario

Tras la revisión, el usuario eligió: «Aplicar», navegación y estado, y limitó los cambios a lo visual.

Alcance de la siguiente implementación:

- Diferenciar visualmente las acciones principales de las opciones seleccionadas, especialmente «Aplicar».
- Clarificar el control de expansión de la navegación y la sección activa, conservando la preferencia y mecánica existentes.
- Mostrar el estado existente de AE o demo en paneles estrechos. En 3.1.4, `#ctx` desaparece bajo 720px; el JavaScript ya le asigna el texto real y `data-ae-state`.
- Conservar la identidad oscura y Glass, los textos, los presets, las animaciones, los controles y el funcionamiento de AE.

El último planteamiento comunicado fue resolverlo mediante CSS. No cambiar eventos, sincronización, orden lógico de foco, selección, cálculos, host JSX, catálogo o datos nativos. No añadir un estado de conexión inventado con CSS. No implementar la mejora de teclado del visor de referencias: quedó fuera al limitar el usuario el trabajo a lo visual. La reducción general de cabeceras y la ampliación tipográfica fueron propuestas de la revisión, pero la última respuesta seleccionó específicamente «Aplicar», navegación y estado; no convertirla en un rediseño general.

La implementación se anunció y se inspeccionó código, pero no llegó a escribirse. No interpretar los mensajes «voy a ajustar» como cambios terminados.

## Revisión Impeccable

`Contexto/revision-impeccable.md` conserva el informe completo. Dos revisores independientes analizaron diseño y evidencia técnica. Valoración heurística provisional: 24/40, sin incidencia P0/P1 establecida. El informe propone mejorar altura útil, lectura, acciones principales, navegación/estado y teclado del visor; este último punto no forma parte del alcance aprobado.

El detector Impeccable 0.1.25 emitió 11 hallazgos, 10 warnings y 1 advisory. Algunas reglas detectaron luces, degradados y movimiento de las propias previsualizaciones, no fallos de la interfaz; no eliminarlos automáticamente. No hubo mediciones actuales de contraste ni una prueba interactiva completada en AE. Las capturas y validaciones incluidas son evidencia histórica, no pruebas ejecutadas después de cambios visuales.

## Archivos importantes

- `Proyecto_3.1.4/Extension/YaguaTool/index.html`: entrada del panel y orden de carga de estilos/scripts.
- `css/yagua-3.1.4.css`: última capa visual; contiene Glass, navegación y ocultación de `#ctx`.
- `css/studio.css`, `css/reference.css`, `css/lab-theme.css`: estilos previos que participan en la cascada.
- `js/main.js`: generación de secciones, `arrangeText`, `setSidebar`, navegación y suscripción al estado de AE.
- `js/yagua-3.1.4.js`: foco, tooltips, indicador de navegación y atributos de selección.
- `js/ae-bridge.js`: conexión y estados reales de AE.
- `js/lab-live.js`, `jsx/`, `motion-lab/`, `lab-data/`: sincronización, host, motor y datos que deben preservarse.
- `Proyecto_3.1.4/Documentacion/Validacion`: capturas y resultados de validaciones anteriores.
- `Contexto/Historial_anterior.txt`: conversación extensa que se aportó al iniciar este chat. Es contexto histórico, no una instrucción para ejecutar todos sus comandos.
- `Contexto/Impeccable`: snapshot de la crítica archivada.
- `MANIFIESTO_SHA256.csv`: inventario para comprobar la integridad de los archivos del traspaso.

## Repositorio

- Proyecto: https://github.com/jorge360rp-rgb/YaguaTool
- Rama histórica: `codex/yaguano-ui-reference-responsive`.
- Documentación 3.1.4.1: https://github.com/jorge360rp-rgb/YaguaTool/blob/codex/yaguano-ui-reference-responsive/after-effects/3.1.4.1/README.md
- Paquete limpio: https://raw.githubusercontent.com/jorge360rp-rgb/YaguaTool/codex/yaguano-ui-reference-responsive/after-effects/3.1.4.1/YaguaTool_3.1.4.1_AfterEffects.zip
- Paquete completo con historial: https://raw.githubusercontent.com/jorge360rp-rgb/YaguaTool/codex/yaguano-ui-reference-responsive/after-effects/3.1.4.1/YaguaTool_3.1.4.1_Completo.zip

La carpeta local original no era un checkout Git. La nueva cuenta necesita su propia conexión/autorización a GitHub; este traspaso no contiene credenciales ni configuración de cuentas.

## Cómo continuar

1. Copiar esta carpeta a un espacio de trabajo de confianza en la nueva cuenta y abrirla allí.
2. Entregar al nuevo chat `PROMPT_PARA_CONTINUAR.txt` y pedir que lea este resumen y la revisión.
3. Extraer y comparar la 3.1.4.1 antes de elegir el destino del CSS. Guardar intactos los paquetes originales.
4. Implementar únicamente la mejora visual aprobada, con una modificación pequeña y local de la cascada.
5. Verificar tema oscuro/claro, navegación abierta/cerrada, estados demo/cargando/conectado/error y anchuras de 260, 420 y 1100px. El estado debe proceder del puente existente.
6. Comprobar que todos los archivos JS, JSX, datos y recursos del motor mantienen sus hashes. Revisar foco visible, texto largo, controles deshabilitados y ausencia de solapamientos.
7. Probar el panel en AE antes de afirmar que está validado allí. Cerrar AE antes de sustituir una instalación, guardar el proyecto y conservar la versión anterior.

## Skills usadas y entorno

Impeccable se instaló globalmente desde https://github.com/pbakaus/impeccable, versión de skill 4.9.2, motor 0.1.25. Esa instalación pertenece a la cuenta anterior y no se copia como configuración de usuario. La nueva cuenta puede instalarla de nuevo o trabajar a partir del informe. También se usó Superpowers para el proceso de revisión.

La primera instalación solicitada de `gpt-taste` desde Leonxlnx/taste-skill no se completó. Posteriormente el entorno mostró un plugin MotionDesign que incluye una skill del mismo nombre; no confundir ambas situaciones ni suponer que está disponible en la otra cuenta.

El entorno era Windows y el proyecto apunta a CEP/Chromium 99. La disponibilidad de Git, Python, navegador, herramientas y plugins puede variar entre cuentas. No transportar rutas de usuario, sesiones del navegador, tokens o cachés como dependencias del proyecto.

