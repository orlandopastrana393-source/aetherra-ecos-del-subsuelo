# AETHERRA — Bosque vivo | alfa 0.3
Actualización de la Crónica de los seis santuarios. Conserva el mundo de 420 × 116 casillas, tres biomas, seis santuarios, minería, colisiones, inventario, recetas originales y clave de guardado `aetherra-v1`. La migración conserva las casillas de los mundos existentes e incorpora los nuevos tipos de monstruo. Las nuevas densidades de árboles extraíbles se aplican al generar un mundo nuevo; la vegetación ornamental aparece también en los anteriores.

## Publicación
Descomprime el ZIP y sube los cuatro archivos a la raíz del repositorio `aetherra-ecos-del-subsuelo`, reemplazando los anteriores. Confirma los cambios. No hace falta cambiar GitHub Pages. Abre el sitio con conexión; el servicio de caché de v0.3 intenta guardar el código para uso posterior sin conexión. El navegador decide si conserva la caché.

## Controles y novedades
- Preferencia por orientación horizontal; aviso al entrar en vertical (se puede continuar en vertical). El navegador controla la orientación física de pantalla.
- Joystick izquierdo: desplazamiento; derecho: dirección de apuntado de 360°. Pulsa Usar para activar el equipo seleccionado, Extraer para minar y Salto para saltar. Puedes activar el uso automático al apuntar en el editor HUD (apagado por defecto).
- ⚙: arrastra los dos joysticks y tres botones, modifica su tamaño y opacidad, restaura o guarda la distribución. La configuración se guarda localmente.
- Siete ranuras: pico, filo fantástico, vara mágica, bloque, linterna, banco y mesa arcana. En PC: A/D o flechas, espacio, F usar, E extraer, C fabricar, M atlas, R santuario, 1–7 seleccionar equipo; apunta tocando o haciendo clic en el mundo.
- Diez recetas. Fabrica un banco con seis maderas, selecciona su ranura y apunta a una casilla libre sobre suelo firme para colocarlo. Acércate para fabricar una mesa arcana y coloca esta para crear un orbe mágico. Las estaciones se recuperan al extraerlas.
- Cinco tipos de monstruos con comportamiento básico, más cinco tipos de fauna ornamental (luciérnagas, mariposas, aves, conejos y escarabajos). La fauna ornamental no es un sistema de animales interactivos.
- Personaje humano pixelado original, más capas de paisaje, hojas texturizadas, flores, partículas, destellos, luz de cristales y magia. Sonidos sintetizados: viento ambiental, aves, insectos, goteo, efectos de extracción, salto, criaturas y magia. El audio comienza después de una interacción.

## Pruebas y límites
Sintaxis Node.js y ejecución visual Chromium 844 × 390 con HTML/JS integrados, almacenamiento simulado por bloqueo de navegación del entorno. Probados dos punteros simultáneos simulados, dirección en ocho ángulos, HUD, fabricación y colocación de banco, escritura y lectura de guardado y migración con datos de prueba. No se ha verificado audio audible, rendimiento táctil real Android, publicación GitHub Pages ni caché offline. No se ha recorrido toda la campaña. No es arte comercial definitivo: sprites y audio son generados por código. Sin música orquestada, fauna interactiva completa, nuevos biomas ni jefes avanzados. No borres el almacenamiento ni generes un mundo nuevo si quieres mantener tu progreso.
