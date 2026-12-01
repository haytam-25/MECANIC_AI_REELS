# MecanicAI Reels

Repositorio de trabajo para crear reels verticales sobre problemas reales de coches y averías que MecanicAI puede ayudar a diagnosticar.

El objetivo del proyecto es que, para preparar un nuevo episodio, solo haga falta:

1. Contar una historia breve.
2. Dejar la grabación de ElevenLabs en `kit-gpt/audio/`.
3. Avisar con `ya está el audio`.

A partir de ahí se genera el guion, se prepara el montaje visual y se sincroniza con la voz.

## Uso rápido

### 1. Contar la historia

Se puede empezar con un mensaje como este:

```text
Quiero un reel sobre un coche que vibra a partir de 80 km/h.
El protagonista piensa que es la dirección, pero al final el problema
son las ruedas mal equilibradas.
```

La historia debe incluir, como mínimo:

- Una situación reconocible.
- El síntoma principal.
- Uno o varios detalles que puedan convertirse en pistas visuales.
- Una explicación o solución concreta al final.

No hace falta escribir el guion ni indicar todos los planos. La conversación debe encargarse de convertir la idea en una anécdota breve en español de España.

### 2. Generar el guion

Primero se prepara un guion listo para pegar en ElevenLabs. Contiene únicamente las palabras que se van a oír, separadas en párrafos por unidad narrativa.

El guion debe:

- Abrir con una situación cotidiana.
- Presentar el problema y sus pistas.
- Mantener un ritmo cercano, ágil y con algo de humor.
- Terminar con una explicación o solución concreta.
- Usar cifras escritas para facilitar su pronunciación.
- Omitir despedidas comerciales e invitaciones a visitar la web.

### 3. Preparar los planos

Con el guion se crean las escenas, los planos provisionales y los subtítulos. Mientras no exista la voz final, se usan tiempos aproximados.

Los materiales editables de cada episodio se conservan en una carpeta propia para poder retomar el trabajo sin reconstruirlos.

### 4. Añadir la voz de ElevenLabs

Colocar la grabación en:

```text
kit-gpt/audio/
```

Debe estar en formato WAV o MP3. Después se puede avisar con:

```text
ya está el audio
```

Si hay varias grabaciones con nombres parecidos, conviene indicar cuál corresponde al episodio. Si la toma final cambia alguna frase, el texto en pantalla debe actualizarse.

## Referencia visual

La referencia aprobada es [Reel-MecanicAI-bateria-sin-musica.mp4](kit-gpt/referencias-escenas/reel-bateria-referencia.mp4).

El episodio de referencia también incluye:

- Fotogramas de las escenas en `kit-gpt/referencias-escenas/`.
- El guion visual y el brief original en `kit-gpt/PROMPT-video-bateria.md`.
- Una descripción adicional de la marca y el kit en `kit-gpt/LEEME.md`.

## Reglas de diseño

- Formato vertical: 1080 × 1920 píxeles.
- Velocidad: 30 fps.
- Duración orientativa: alrededor de un minuto.
- Orientado a TikTok, Instagram Reels y YouTube Shorts.
- Español de España, cercano y claro.
- Cartoon 2D plano, con contornos gruesos.
- Contorno principal: `#1b1d24`.
- Colores alegres y planos.
- Cabezas grandes y expresiones fáciles de reconocer.
- Cambios de plano cada 2–4 segundos cuando acompañen la acción.
- Rebotes suaves y barridos breves.
- Sin marcas de coches, baterías, talleres o recambios de terceros.

### Personajes

Cuando reaparezcan, conservar su diseño:

- Protagonista: pelo castaño despeinado.
  - En casa: pijama azul a rayas.
  - En la calle: sudadera verde.
- Mecánico: bigote, gorra roja y mono azul grisáceo.
- Coche compacto: turquesa `#2fb3a7`.

### Subtítulos

- Grandes y centrados en la zona inferior.
- De una o dos líneas.
- Mayúsculas.
- Tipografía condensada gruesa, preferiblemente Barlow Condensed Black.
- Texto blanco con borde oscuro.
- Una o dos palabras clave en amarillo `#ffd23f` o naranja `#ff7a1a`.
- Respetar tildes y signos de apertura.
- Escribir siempre **MecanicAI**, con esa capitalización.

## Audio y montaje

- Usar la grabación de ElevenLabs como voz principal.
- Mantener su velocidad y tono naturales.
- Sin música de fondo.
- Añadir solo efectos puntuales que nazcan de la acción: llave, clic, golpe de puerta, etc.
- Ajustar gestos, cortes y subtítulos a las frases y pausas reales de la locución.
- Revisar que se oye completa la última palabra.
- Comprobar que los subtítulos siguen el ritmo de la voz.

## Cierre obligatorio

Después de la última frase se deja aproximadamente 1,4 segundos de silencio.

El plano final contiene:

- Fondo oscuro.
- Logo oficial intacto y centrado.
- Únicamente `mecanicai.org` debajo del logo en gris claro.
- Sin lema.
- Sin botón.
- Sin sello «GRATIS».
- Sin llamada a la acción.

El archivo final debe ser:

- MP4.
- Códec de vídeo H.264.
- Audio AAC.
- Resolución vertical 1080 × 1920.
- 30 fps.

Debe exportarse en la raíz del proyecto con este nombre:

```text
Reel-MecanicAI-<tema>.mp4
```

Por ejemplo:

```text
Reel-MecanicAI-bateria.mp4
```

Las versiones aprobadas se conservan al publicar revisiones.

## Estructura del proyecto

```text
.
├── README.md
├── AGENTS.md
├── .gitignore
├── content/
│   └── reels exportados y versiones aprobadas
└── kit-gpt/
    ├── LEEME.md
    ├── PROMPT-video-bateria.md
    ├── portada-ejemplo.png
    ├── audio/
    │   └── voces de ElevenLabs y muestras
    ├── logo/
    │   └── logo oficial y variantes
    └── referencias-escenas/
        └── fotogramas y reel de referencia
```

Los vídeos y las grabaciones están excluidos del control de versiones mediante `.gitignore`. Los guiones, prompts, documentación e imágenes de referencia deben mantenerse editables en el repositorio.
