# AETHERRA — Infección | 0.6
Campaña arcade fantástica lateral, en Canvas 2D. Esta edición reemplaza la exploración y la minería de 0.5 por fases con encuentros y jefes. Conserva el motor gráfico procedural, los dos joysticks, los controles horizontales y la personalización del HUD.

## Publicar
Extraer el ZIP y subir `index.html`, `game.js`, `sw.js` y `README.md` a la raíz de tu repositorio AETHERRA, reemplazando los anteriores. Confirmar cambios y verificar Actions. No requiere dependencias externas. Si la caché muestra la versión antigua, abrir en incógnito. La primera carga requiere conexión; el service worker intenta conservar los archivos para uso posterior sin conexión.

## Cómo jugar
- Campaña: 36 fases generadas, seis capítulos, tres oleadas y un jefe por fase. Avanza hacia el sello, supera las oleadas y abre el camino. Los jefes entran en frenesí al bajar del 48% de salud.
- Móvil: gira el dispositivo; joystick izquierdo para moverte, derecho para apuntar en 360°, botones salto, pulso y onda. HUD permite arrastrar controles, modificar tamaño/opacidad y activar uso automático al apuntar.
- PC: A/D o flechas, espacio para salto, F para pulso, E para onda, ratón para orientar y activar el poder, I para inventario, Esc para lobby/continuar.
- Lobby: selecciona fases desbloqueadas, equipa o mejora cinco equipos de fantasía, compra vitalidad/agilidad y tres comodines con monedas ganadas jugando. Equipa los comodines antes de iniciar; se consumen por fase. Los enemigos dejan monedas; determinados jefes desbloquean equipo o comodines. No hay pagos reales, publicidad ni cajas de botín.
- Se guarda el perfil arcade bajo `aetherra-arcade-06`; no se modifica la partida de exploración anterior `aetherra-v1`. No se reanuda una fase a mitad tras cerrar la página; sí se conserva el progreso de campaña, equipo y monedas.

## Estado de las pruebas y límites
Se verificó la sintaxis de JavaScript y el renderizado en Chromium con el código integrado en una página de prueba (el entorno bloquea navegación directa a archivos locales). Se probó desplazamiento con teclado y aparición de la primera oleada, finalización simulada de oleadas y jefe, desbloqueo de fase 2 y compra de equipo. No se ha recorrido toda la campaña jugando normalmente ni calibrado su dificultad; los capítulos reutilizan biomas y arquetipos con variaciones procedurales. Los efectos visuales y sonidos son generados por código, no son recursos de una producción AAA. Falta validar tacto, audio, almacenamiento real, rendimiento y caché en Android/GitHub Pages. El modo horizontal requiere girar el dispositivo si el navegador no permite bloquear orientación.
