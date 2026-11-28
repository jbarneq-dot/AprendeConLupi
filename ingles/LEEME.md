# Inglés con Lupi

Juego para aprender inglés hablando y escuchando a Lupi. La página es `ingles.html`, en la carpeta de arriba.

## Cómo va

Hecho: la entrada, el menú, Lupi animada y, en «Habla con Lupi», cinco conversaciones guiadas de siete preguntas (saludos, colores, animales, comida y números) y la charla libre («Pregúntame lo que quieras»).

Falta: las lecciones. Mientras no tengan contenido, «Niveles», «Temas», «Cursos» y «Trabajos» no salen en el menú (llevan `pronto: true` en `PUERTAS`; se quita cuando tengan lecciones). La voz de Lupi ya está grabada entera; lo que contesta en la charla libre suena con su voz de Inworld o, si falla, con la del aparato.

Lupi habla despacio y dice cada frase en inglés y en español. El niño puede dejar solo el inglés con el botón «Inglés y español».

## Cómo funciona la conversación

- Lupi pregunta y el niño contesta hablando, escribiendo o tocando una respuesta.
- Si Lupi no entiende, primero pide repetir, luego lo explica en español y enseña respuestas para tocar, y a la tercera da la solución y sigue.
- «No lo entiendo» explica la pregunta en español y la repite en inglés más despacio. Al tocar una palabra en inglés, Lupi la dice y enseña qué significa.
- Según la edad: hasta 8 años enseña siempre respuestas para tocar; desde 9 años pide la frase entera. Cuanto más pequeño, más despacio habla.
- En la charla libre el niño pregunta lo que quiera, en español o en inglés. La pregunta va al intermediario, que es quien habla con la inteligencia artificial; la página no guarda la conversación.
- Cada conversación terminada da estrellas, que se suman a las de los demás juegos.

Con el código de la charla libre, lo que dice el niño se graba en la página y lo pasa a texto el intermediario, que entiende el español y el inglés a la vez y no guarda nada. Sin código, o si eso falla, se usa el servicio del propio navegador, que solo entiende el idioma que se le pone (funciona en Chrome, Edge y Safari, y no en Firefox). El juego no guarda la voz.

## Qué hay aquí

- `audio/indice.json` dice qué archivo grabado corresponde a cada frase de Lupi. La clave es el idioma y la frase exacta, por ejemplo `en|Hello! What's your name?`.
- `audio/en-….mp3` y `audio/es-….mp3` son las frases grabadas con la voz de Lupi.
- `audio/prueba.wav` es solo un sonido para comprobar que Lupi mueve la boca con un audio grabado.

Cuando una frase no tiene audio grabado, Lupi usa la voz del propio aparato. Si la frase lleva el nombre del niño, se usa la grabada sin el nombre. La voz grabada va algo más despacio para los pequeños y con «Más despacio», sin que cambie el tono.

## Qué guarda del niño

El apodo, la edad, el nivel y las conversaciones hechas se guardan solo en su aparato, con el nombre `lupi-ingles-v1`. Las estrellas y el tiempo de uso se suman a los de los demás juegos con el nombre `ingles`.
