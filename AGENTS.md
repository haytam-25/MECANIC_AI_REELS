# Reels de MecanicAI

Cuando el usuario cuente una historia para un reel, úsala como punto de partida y produce el episodio siguiendo estas instrucciones. El usuario puede cambiar cualquier preferencia para un episodio concreto.

La referencia aprobada es [Reel-MecanicAI-bateria-sin-musica.mp4](Reel-MecanicAI-bateria-sin-musica.mp4). Consulta su ritmo, sus encuadres, sus subtítulos y su último plano. El prompt y las imágenes de `kit-gpt/` documentan el episodio de la batería. Para el sonido y el cierre, manda la versión aprobada.

## Cuando llegue la historia

1. Convierte la idea en una anécdota breve en español de España. Abre con una situación reconocible, desarrolla el problema con pistas que se puedan dibujar y remata con una explicación o solución concreta. Adapta los personajes, lugares y número de escenas a la historia. La grúa, el ticket y los tres sospechosos eran recursos de aquel episodio.
2. Entrega en el chat un bloque de **guion listo para pegar en ElevenLabs**. Incluye únicamente las palabras que se van a oír, con un párrafo por unidad narrativa, cifras escritas para pronunciarlas y puntuación que dé aire a los remates. Mantén un tono cercano, ágil y con humor. La última frase resuelve la historia. Omite las despedidas comerciales y las invitaciones a visitar la web.
3. Con ese mismo guion, prepara los planos, dibuja las escenas nuevas y monta una versión visual provisional. Conserva en una carpeta del episodio el guion y los materiales editables necesarios para retomar el trabajo en otra sesión. Usa tiempos provisionales hasta tener la voz. La duración orientativa es de un minuto.
4. Indica al usuario que puede dejar su voz de ElevenLabs en `kit-gpt/audio/` en WAV o MP3 y avisar con «ya está el audio». Si ya la ha entregado con la historia, pasa directamente al montaje sincronizado.

## Cómo debe verse

- Vídeo vertical 9:16, 1080 × 1920, 30 fps. Dibuja escenas originales en cartoon 2D plano, con contornos gruesos en `#1b1d24`, colores alegres, cabezas grandes y expresiones que se entiendan en la pantalla del móvil.
- Si reaparecen los personajes, conserva su aspecto. El protagonista lleva pelo castaño despeinado, pijama azul a rayas en casa y sudadera verde en la calle. Su compacto es turquesa `#2fb3a7`. El mecánico lleva bigote, gorra roja y mono azul grisáceo. Dibuja coches, herramientas y recambios sin marcas de terceros.
- Alterna planos generales y detalles cada 2–4 segundos cuando acompañen la acción. Anima gestos, objetos y reacciones. Usa rebotes suaves y barridos breves como en el reel aprobado.
- Compón los textos como capas editables. Usa subtítulos grandes, centrados en la zona inferior con margen para la interfaz del móvil, de una o dos líneas. Tipografía Barlow Condensed Black o una condensada gruesa equivalente, mayúsculas blancas con borde oscuro. Destaca una o dos palabras en amarillo `#ffd23f` o naranja `#ff7a1a`. Respeta tildes y signos de apertura. Escribe siempre la marca **MecanicAI**, con esa capitalización.

## Cuando llegue el audio

- Localiza la grabación del episodio en la carpeta indicada. Distingue la nueva toma de las muestras y narraciones anteriores. Si hay varias candidatas y el nombre o el contenido no permiten identificarla, pregunta cuál usar.
- Usa la grabación de ElevenLabs como voz principal, a su velocidad y tono naturales. Escúchala, localiza las frases y pausas reales y ajusta a ellas cortes, gestos y subtítulos. Si el usuario cambió una frase al grabarla, actualiza el texto en pantalla.
- Mantén la mezcla **sin música de fondo**. Añade solo efectos puntuales que nazcan de la acción, como una llave, un clic o un golpe de puerta. Colócalos en el gesto o la pausa correspondiente y deja la voz en primer plano.
- Termina la locución en la última frase de la historia. A continuación, deja **aproximadamente 1,4 segundos de silencio** con el [logo oficial](kit-gpt/logo/logo-1024.png) intacto, centrado sobre fondo oscuro, y debajo únicamente **mecanicai.org** en gris claro. Usa texto sencillo para la URL. Omite lema, botón, sello «GRATIS» y llamada a la acción en ese plano.
- Exporta un MP4 H.264 con audio AAC en la raíz, con el nombre `Reel-MecanicAI-<tema>.mp4`. Conserva las versiones aprobadas al hacer revisiones. Comprueba que el archivo se reproduce hasta el final, que se oye entera la última palabra, que los subtítulos siguen la voz y que la cartela final queda en silencio. Entrega un enlace directo al MP4.
