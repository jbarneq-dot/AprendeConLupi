# Inglés con Lupi

Juego para aprender inglés hablando y escuchando a Lupi. La página es `ingles.html`, en la carpeta de arriba.

## Cómo va

Hecho: la entrada, el menú, Lupi animada y cinco conversaciones guiadas en «Habla con Lupi» (saludos, colores, animales, comida y números).

Falta: la voz grabada de Lupi, las lecciones y la conversación libre, en la que Lupi entiende cualquier respuesta.

## Cómo funciona la conversación

- Lupi pregunta y el niño contesta hablando, escribiendo o tocando una respuesta.
- Si Lupi no entiende, primero pide repetir, luego lo explica en español y enseña respuestas para tocar, y a la tercera da la solución y sigue.
- «No lo entiendo» explica la pregunta en español y la repite en inglés más despacio. Al tocar una palabra en inglés, Lupi la dice y enseña qué significa.
- Según la edad: hasta 5 años Lupi habla en los dos idiomas y enseña siempre respuestas para tocar; desde 9 años pide la frase entera.
- Cada conversación terminada da estrellas, que se suman a las de los demás juegos.

El micrófono usa el servicio del propio navegador para pasar la voz a texto. Funciona en Chrome, Edge y Safari, y no en Firefox. El juego no guarda la voz.

## Qué hay aquí

- `audio/indice.json` dice qué archivo grabado corresponde a cada frase de Lupi. Ahora está vacío.
- `audio/prueba.wav` es solo un sonido para comprobar que Lupi mueve la boca con un audio grabado.

Cuando una frase no tiene audio grabado, Lupi usa la voz del propio aparato.

## Qué guarda del niño

El apodo, la edad, el nivel y las conversaciones hechas se guardan solo en su aparato, con el nombre `lupi-ingles-v1`. Las estrellas y el tiempo de uso se suman a los de los demás juegos con el nombre `ingles`.
