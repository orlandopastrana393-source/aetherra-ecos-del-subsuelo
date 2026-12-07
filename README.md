# AETHERRA v0.8 — Ecos de la Convergencia

Actualización del juego web 2D original. Publicación estática mediante GitHub Pages. Conserva el guardado de campaña v0.6/v0.7, arsenal, mejoras, monedas, comodines y ajustes del HUD. Las reliquias de la nueva campaña se obtienen completando fases de v0.8, incluso si ya habían sido completadas en versiones anteriores.

## Instalar
Descomprime el ZIP y sube sus cuatro archivos a la raíz del mismo repositorio `aetherra-ecos-del-subsuelo`, reemplazando los anteriores. Confirma los cambios y comprueba que GitHub Actions indique éxito. Abre la página en horizontal. La versión de caché es 08; prueba en incógnito si ves una versión antigua. El modo sin conexión requiere una primera carga completa mediante HTTPS.

## Juego
- 36 rutas de plataformas distintas, generadas determinísticamente a partir de parámetros por fase, con ascensos, descensos, huecos y cuatro arenas por fase. No son 36 niveles dibujados individualmente: comparten un sistema de composición y familias artísticas.
- Las plataformas tienen colisión independiente de su dibujo. Saltar desde abajo permite atravesarlas; caer demasiado devuelve al último sello superado con un coste de ocho puntos de salud (mínimo un punto).
- El fragmento luminoso se recoge en la tercera arena y permite iniciar el encuentro final. Completar una fase registra su fragmento permanente una sola vez. Con seis fragmentos se desbloquea el doble salto; con dieciocho, el planeo al mantener salto durante la caída.
- Controles horizontales: joystick izquierdo para movimiento, derecho para dirección de magia, salto, pulso y onda. HUD configurable, inventario y opciones de asistencia. En PC: flechas o WASD, espacio, F y E según controles heredados.
- Música original sintetizada por Web Audio y opción para desactivarla independientemente del sonido. El navegador puede exigir una interacción antes de permitir audio.
- Fondos con profundidad, ruinas y árboles dibujados por código como siluetas completas, texturas internas, cristales, hongos, cascadas decorativas, iluminación y portales. No se han usado ilustraciones copiadas de otros juegos.

## Bestiario
- 400 entradas procedurales: 25 anatomías originales por 16 combinaciones morfológicas. Las formas alteran color, ornamentos, cuernos, armaduras, espinas y apéndices; no son 400 diseños dibujados individualmente.
- Las criaturas se distribuyen por encuentros de campaña; el bestiario permite consultar las 400 desde el lobby. Los comportamientos siguen agrupados en cinco arquetipos.

## Alcance y pruebas
Pruebas en Chromium de inicio, renderizado, navegación del lobby y bestiario, generación de 36 rutas, aparición de tres criaturas mediante posicionamiento simulado y verificación de 400 nombres e imágenes de sprites distintas. Sintaxis validada mediante Node. No se ha probado una partida íntegra de cada fase ni el rendimiento, orientación o audio en Android real. Arte y música procedurales/sintetizados, no recursos pintados a mano. Se reutilizan los cinco arquetipos de comportamiento de enemigos y la lógica de jefes anteriores; no incluye 900 monstruos ni la campaña final de 41 regiones. Las imágenes son capturas de ejecución, no arte conceptual. Esta versión sigue siendo un prototipo en desarrollo.
