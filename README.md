# Diario de Cultivo · Prueba

**Esta es una copia de prueba separada** de [Diario de Cultivo](https://fefalab-netizen.github.io/grow-diary-es/) (la versión en español de [Grow Log](https://fefalab-netizen.github.io/grow-diary/)). Sirve para probar cambios por separado. Abre [el sitio de prueba](https://fefalab-netizen.github.io/diarios-de-prueba/) en un teléfono, o abre `index.html` en un navegador.

Es igual a la versión en español (mismas funciones, efectos, referencia de problemas y dibujos pixel art), con estas diferencias:

- **Almacenamiento propio:** usa su propia base de datos (`growDiary2.prueba`) y sus propias claves (`growDiary.*.prueba`). No lee ni cambia los datos de la versión en inglés ni de la versión en español. Los respaldos exportados se pueden importar entre las tres.
- **Etiqueta "Prueba":** junto al título, en la barra superior, hay una pequeña etiqueta "Prueba" para distinguirla. El título de la pestaña es "Diario de Cultivo · Prueba".
- **Plantas de ejemplo:** la primera vez que se abre, si no hay datos guardados, se crean 4 plantas de ejemplo con crecimiento inventado: Gelato #1 (floración), Blue Dream (vegetativo), Mimosa (plántula) y Wedding Cake (cosechada, con cosecha registrada y 2 frascos de curado). Están repartidas en 2 salas, Carpa 1 y Exterior, con entradas de diario, fotos de ejemplo dibujadas y algunas etiquetas de problemas. En **Respaldo y almacenamiento** (el botón de la hoja, arriba a la derecha) está **Restablecer demo**, que borra todo lo de esta copia y vuelve a crear las plantas de ejemplo, después de pedir confirmación. Las plantas de ejemplo solo se crean en esta copia de prueba.
- **Minijuego "Plagas":** en Inicio, el botón **🐛 Plagas** (o **Jugar: plagas** en Respaldo y almacenamiento) hace aparecer bichos pixel art (araña roja, oídio, mosquitas del sustrato y pulgones, los mismos dibujos de la Referencia) que caminan sobre las tarjetas de las plantas y las fotos. Tócalos para eliminarlos y sumar puntos; el récord se guarda en esta copia. El diario sigue funcionando normalmente mientras juegas. El marcador flotante (arriba a la derecha) tiene pausa (❚❚) y cerrar (✕). Solo existe en esta copia de prueba.

Todo lo que escribes se guarda solo en ese navegador de ese dispositivo. Aquí no se sube nada.

## Referencia de problemas de plantas

La pantalla **Referencia** (Inicio → Referencia) describe plagas, enfermedades, problemas de nutrientes y estrés ambiental comunes: cómo se ven, qué los causa, cómo prevenirlos y cómo tratarlos empezando por lo más suave. Es una guía general, no asesoramiento profesional. Evita pulverizar las flores al final de la floración y sigue siempre la etiqueta del producto y las leyes locales.

El texto está en un solo bloque reemplazable dentro de `index.html`, entre `/*REF*/` y `/*ENDREF*/`. Los dibujos pixel art están en su propio bloque entre `/*SPRITES*/` y `/*ENDSPRITES*/`, y las plantas de ejemplo en su propio bloque (`PRUEBA ONLY`).

Fuentes usadas (cada ficha enlaza sus 1-3 fuentes): las Pest Notes de UC IPM (Universidad de California), la Royal Horticultural Society (RHS), el manual de manejo integrado de plagas para cannabis y la guía de enfermedades del cannabis del Gobierno de Columbia Británica, los servicios de extensión de Purdue, Virginia Tech, Oregon State, Utah State, UF/IFAS, Rutgers, NC State, Kentucky, Maryland, Iowa State, Michigan State y Ontario OMAFRA, un artículo de Applied Sciences (MDPI) sobre carencias de nutrientes en cannabis, y la guía de estrés por calor de Sensi Seeds.
