# AETHERRA — Ecos del subsuelo | alfa 0.1
Juego original de aventura lateral con pixel art procedural y fondos multicapa (Canvas 2D; no motor 3D). Sin bibliotecas, cuentas, publicidad ni compras. Mundo procedural finito de 420 × 116 bloques, tres biomas, minería, colocación de piedra, criaturas fantásticas, combate de energía no gráfico, cinco recetas, objetivos iniciales, partículas, audio sintetizado y guardado local. 

## Publicar
Crea un repositorio público nuevo `aetherra-ecos-del-subsuelo`, sin README inicial. Descomprime el ZIP y sube `index.html`, `game.js`, `sw.js` y `README.md` a la raíz. Confirma cambios. Settings > Pages > Deploy from a branch > main > / (root) > Save. Abre la URL que GitHub muestre al terminar Actions.

## Controles
Móvil: botones de izquierda/derecha, salto, usar y extraer. Toca un bloque próximo para extraerlo; selecciona el bloque en la barra para colocar piedra tocando un espacio vacío. El botón Crear abre las recetas. La barra elige pico, filo básico, vara, bloque o linterna. PC: A/D o flechas, espacio, F usar, E extraer, C fabricación, 1–5 equipar. Orientación horizontal recomendada.

## Progreso
Extrae madera del árbol cercano y piedra/tierra. Explora o excava hacia el subsuelo para obtener cobre y cristal. Fabrica equipo con materiales y explora los otros biomas. El filo inicial de energía está disponible desde el principio; la vara y la linterna deben fabricarse. Se conserva el mundo modificado, inventario, equipo, posición y objetivos en localStorage; las criaturas se regeneran al reabrir. El mundo nuevo reemplaza el anterior. Sin conexión: requiere primera carga exitosa bajo HTTPS y registro completo del service worker; no garantizado en todos los navegadores. No resuelve un bloqueo de red en la primera visita.

## Límites
Alfa, no juego comercial acabado: no incluye multijugador, jefes, construcción avanzada, música compuesta, arte dibujado a mano, simulación de líquidos, sistema de guardados múltiples o mundo infinito. Efectos sonoros sintetizados, no grabaciones. La dificultad y rendimiento deben validarse en Android real. Nombre provisional sin comprobación de marca.
