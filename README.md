# Proyecto Musical

Aprendiendo conceptos de Machine Learning y Estadística con música.

## Mapa Musical 

**versión**: 0.1

## Objetivo

Construir un espacio musical basado en cómo percibimos la música, independientemente de géneros, popularidad o calidad, basadas en variables subjetivas (dimensiones) que posiblemente formarán constructos.

El modelo no pretende responder:

- ¿Cuál es la mejor banda?
- ¿Cuál es el mejor álbum?
- ¿Cuál es  el mejor género?

Sino:

- ¿Cómo se siente esta música?
- ¿Qué características percibe el oyente?
- ¿Qué artistas se parecen realmente entre sí?

La idea general fue de [Francisco Vázquez](@fcoavc) y con ayuda de [Copilot](https://copilot.com/) este proyecto fue tomando forma.

## Unidad de análisis

La unidad básica es la canción. Actualmente el proyecto está en una fase de prueba, por lo que sólo algunas canciones están presentes. Se espera que en un futuro sea posible tener:

- Canción
- Álbum (promedio)
- Artista (promedio)

Las dimensiones se califican canción por canción.

Posteriormente:

- El álbum es el promedio de sus canciones.
- El artista es el promedio de sus álbumes.

##Escala

Para medir las canciones, se utilizan escalares ordinales. Las etiquetas se describen a continuación.

Valores válidos

|Valor|	Significado|
|--------|-------------|
|1|	Muy bajo|
|2|	Bajo|
|3|	Medio|
|4|	Alto|
|5|	Muy alto|

El valor 0 puede ser utilizado cuando la dimensión evaluada no se encuentre presente, por ejemplo:

- Calidad vocal = 0 en música instrumental. 
- Expresividad vocal = 0 en música instrumental.

## Dimensiones

| Variable | Descripción |
|-----------|-------------|
| Ene | Energía percibida de la canción |
| Mel | Fuerza y memorabilidad de la melodía |
| Rit | Importancia del componente rítmico |
| Atm | Capacidad para generar una atmósfera |
| Int | Intensidad emocional |
| Inst | Complejidad y riqueza instrumental |
| Dens | Cantidad de elementos simultáneos |
| Sof | Sofisticación musical |
| Voz | Calidad técnica de la voz |
| Expr | Capacidad expresiva de la interpretación |

Para puntuar una canción, se debe contestar estas preguntas.

⚡ **Energía**

_¿La pondrías como despertador?_

Mide:

- impulso
- agresividad
- velocidad percibida
- potencia

Ejemplos con canciones populares:

- Yesterday: 1
- Hotel California: 3
- Highway Star: 5
- Painkiller: 5

________________________________________

🎵 **Melodía**

_¿Qué tan fácil es recordar la melodía después de escucharla?_

Mide:

- memorabilidad
- protagonismo melódico

Ejemplos:

- música muy experimental: 1
- rock promedio: 3
- Yesterday: 5

________________________________________

🥁 **Ritmo**

_¿Te impulsa a moverte?_. 

No implica rapidez. Puede ser:

- bailar
- mover el pie
- mover la cabeza
- Groove

Ejemplos

- baladas muy estáticas: 1
- rock clásico promedio: 3
- Another One Bites The Dust: 5

________________________________________

🌫️ **Atmósfera**

_¿Te sumerge en un ambiente particular?_

Mide:

- ambientación
- inmersión
- sensación de espacio

Ejemplos:

- rock muy directo: 1
- pop promedio: 3
- Dark Side of the Moon: 5

________________________________________

❤️ **Intensidad emocional**

_¿Qué tan difícil es permanecer indiferente?_

No importa si la emoción es positiva o negativa.

Ejemplos:

- música de fondo: 1
- emocionalmente notable: 3
- El Triste: 5

________________________________________

🎹 **Digitalización** (o Paleta musical)

_¿Qué tan apoyada está la música en elementos electrónicos o efectos modernos?_

Ejemplos

- acústico:1 
- híbrido: 3
- synth-pop: 5

________________________________________

🎻 **Densidad sonora**

_¿Qué tan grande o llena suena la música?_. No depende del número de músicos.

Ejemplos

- voz y guitarra
- banda estándar: 3
- José José con orquesta: 5

________________________________________

🧠 **Sofisticación musical**

_¿Qué tan elaborada es la composición?_

Incluye:

- cambios de compás
- síncopas
- estructuras complejas
- armonías elaboradas

Ejemplos

- Back In Black: 1
- Hotel California: 3
- Rush: 5

________________________________________

🎤 **Calidad vocal**

_¿Qué tan competente es técnicamente el cantante?_

Mide:

- afinación
- rango
- control
- técnica

Ejemplos

- voz muy limitada o la canción no exige dificultad: 1
- cantante promedio: 3
- Dimash: 5

________________________________________

🎭 **Expresividad vocal**

_¿Qué tan bien interpreta la canción?_

Mide:

- personalidad
- emoción transmitida
- teatralidad
- actuación vocal

Ejemplos:

- interpretación plana: 1
- interpretación correcta: 3
- Freddie Mercury: 5

________________________________________


## Temas Pendientes para futuras versiones

Incorporación de nuevas dimensiones como:

**Emoción predominante**

Posiblemente como categoría no numérica.

Ejemplos:

- Oscura
- Épica
- Romántica
- Nostálgica
- Alegre
- Despreocupada
- Agresiva
- Dramática

**Innovación**

¿Es una canción genérica o resulta innovadora (incluso décadas después)?

Ejemplos:

- Fusiones (ska con norteño), 
- canciones fuera del molde (rock con orquesta).

Aún no forman parte de los cálculos.

