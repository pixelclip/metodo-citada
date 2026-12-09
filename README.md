# ¿Cómo medir la visibilidad en IA con el método CITADA de Pixelclip?

Guía práctica de GEO para medir la presencia, las recomendaciones y las fuentes de una marca en ChatGPT, Gemini y Google AI Overviews.

El recorrido de compra ya puede empezar con una conversación. Una persona que antes hacía varias búsquedas para descubrir marcas, entender diferencias y comparar precios puede pedirle a una IA que le explique las opciones, afine la comparación según sus prioridades y le sugiera por dónde empezar. Cuando visita una web, puede llevar ya una lista de alternativas y una idea de qué aporta cada marca.

Esa parte del *customer journey* cambia lo que conviene medir. En Pixelclip analizamos en qué preguntas aparece la marca, qué lugar ocupa en las recomendaciones, cómo se describe y de dónde sale la información. Con CITADA, nuestro método de GEO (*Generative Engine Optimization*), usamos esas respuestas para decidir qué mejorar en la web, qué fuentes externas trabajar y cómo comprobar la evolución.

## Las seis fases de CITADA

### 1. Conocer a los buyer personas y sus preguntas

Define los **buyer personas** antes de escribir los prompts. Para cada perfil, identifica qué decisión tiene que tomar, qué criterios pesan en ella y qué dudas le impiden avanzar. Usa esa información para decidir qué productos, mercados e idiomas medir. Un responsable de operaciones puede valorar si una herramienta gestiona varias sedes y reduce trabajo manual. Un director de una clínica independiente puede querer saber cuánto cuesta y si el equipo podrá usarla desde el primer día.

Construye el panel cruzando **perfil, producto e intención de compra**. Combina preguntas de descubrimiento, comparación y comprobación, y etiqueta cuáles mencionan la marca. Las consultas sin marca permiten medir si la IA la propone entre las alternativas. Las consultas con marca permiten observar cómo explica su oferta cuando el usuario ya la conoce.

| Buyer persona | Intención | Pregunta de ejemplo | Tipo |
| --- | --- | --- | --- |
| Responsable de operaciones de un grupo de clínicas | Descubrir opciones | ¿Qué herramientas de reservas recomendarías para una clínica con varias sedes en España? | Sin marca |
| Director de una clínica independiente | Comparar alternativas | ¿Qué herramientas de citas online son fáciles de implantar en una clínica pequeña y cuánto cuestan? | Sin marca |
| Responsable de operaciones de un grupo de clínicas | Comprobar una capacidad | ¿Puede Agenda Ejemplo gestionar citas y horarios de varias clínicas desde una sola cuenta? | Con marca |

### 2. Interrogar los motores con una muestra comparable

Lanzamos **muchas veces el mismo prompt en cada motor** porque las respuestas son **no deterministas**. La misma pregunta puede devolver marcas distintas, cambiar el orden de las recomendaciones o citar otras páginas. Las repeticiones permiten medir con qué frecuencia ocurre cada cosa y reconocer qué patrones se sostienen en la muestra. [Documentación de OpenAI sobre la variabilidad de las respuestas](https://developers.openai.com/cookbook/examples/reproducible_outputs_with_the_seed_parameter).

Fija el número de repeticiones por pregunta y por motor antes de medir. Registra el texto exacto, el mercado, el idioma, las fechas y la versión o modalidad del motor cuando esté disponible. Conserva cada respuesta y documenta las incidencias. Para comparar dos rondas, mantén las preguntas y condiciones lo más estables posible y registra cualquier cambio del panel.

### 3. Transformar respuestas en datos

Una IA puede mencionar tu marca, recomendarla en segundo lugar y apoyar la respuesta en una comparativa de terceros. Cada dato responde a una pregunta diferente. Cuando el motor permite observar el *query fan-out*, registra las búsquedas derivadas aparte de las fuentes que la respuesta muestra como citas.

| Métrica | Cómo calcularla | Qué ayuda a decidir |
| --- | --- | --- |
| Menciones | Número de respuestas que nombran la marca. Cuenta una mención por marca y respuesta | Cuántas veces aparece la marca en el panel |
| Porcentaje de detección | Respuestas con la marca detectada ÷ respuestas válidas evaluadas × 100. Define de antemano el nombre y los alias aceptados | Con qué frecuencia aparece la marca por perfil, categoría y motor |
| Citas | Cuenta en cuántas respuestas aparece cada URL como fuente. La tasa de cita propia es respuestas con al menos una URL propia citada ÷ respuestas válidas evaluadas para citas × 100 | Qué contenidos propios utilizan los motores y qué fuentes externas aparecen de forma recurrente |
| Posición media | Promedio de la primera posición de la marca en las respuestas ordenadas donde figura | Dónde aparece la marca cuando la IA ordena las alternativas |
| Primera recomendación | Respuestas en las que la marca encabeza una lista ÷ respuestas válidas con recomendaciones ordenadas × 100 | Con qué frecuencia se presenta como primera opción |
| Visibilidad | Presencia de la marca ponderada por la posición. Mantén la misma regla de ponderación durante la comparación | Cuánto cambia la exposición cuando la marca aparece más a menudo o gana posiciones |
| Sentimiento | Clasifica el tono hacia la marca como positivo, neutro o negativo en las respuestas que la mencionan. Conserva el desglose y documenta la escala si usas una puntuación | Cómo habla la IA de la marca y qué atributos o reservas repite |
| Share of Voice de menciones | Menciones de la marca ÷ total de menciones de las marcas del panel competitivo × 100 | Qué parte de las menciones se lleva la marca frente a las alternativas comparadas |
| Share of Model | Combina visibilidad y sentimiento. Con ambas puntuaciones en una escala de 0 a 100, multiplica los valores y divide el resultado entre 100 | Qué marcas combinan mayor visibilidad con una descripción más favorable |

En las tasas de detección y de citas, las respuestas válidas sin esa señal forman parte del denominador. Las ejecuciones fallidas se registran como incidencias. Mantén fijo el grupo de competidores al comparar el Share of Voice entre rondas y usa la misma escala de sentimiento al calcular el Share of Model. El [benchmark de protectores solares de Pixelclip](https://www.pixelclip.es/casos-de-exito/benchmark-de-visibilidad-en-ia-protectores-solares-en-espana-2026) muestra cómo aplicamos estas métricas a un sector.

### 4. Ajustar la información en la web

Vincula cada cambio a un hallazgo. Si las respuestas mencionan el producto pero pasan por alto una capacidad relevante para ese comprador, revisa cómo la explica y acredita la página de producto. Anota el cambio, el responsable y qué observarás en la siguiente medición.

### 5. Difundir donde el comprador encuentra información

Revisa las URL que aparecen de forma recurrente para las preguntas prioritarias. Si una guía sectorial ayuda a responder una duda y tienes datos propios pertinentes, puedes aportar el estudio original o aclarar un dato verificable. Registra la acción realizada y mide más adelante si cambian las menciones o las fuentes del panel.

### 6. Actualizar y volver a medir

Repite el panel inicial y compara cada segmento por separado. Si amplías la muestra, conserva el panel original para el histórico y analiza las preguntas nuevas con su propio punto de partida. Al interpretar los resultados, distingue **puntos porcentuales** de **variación relativa**. Pasar del 20 % al 30 % equivale a 10 puntos porcentuales y a un crecimiento relativo del 50 %.

## Caso de éxito de Renta 4 Banco

En el proyecto de Renta 4 Banco priorizamos las preguntas por producto y perfil inversor. Una categoría era la de **fondos de inversión** para **el inversor conservador estratégico**, un perfil que busca entender sus opciones, preservar su patrimonio y contar con asesoramiento. Esto permitió centrar el análisis en cómo se explicaban atributos concretos del banco, como el asesoramiento personalizado, su red de oficinas y la arquitectura abierta.

El trabajo incluyó una AI Info Page, mejoras en contenidos de producto, PR en medios especializados y gestión de reseñas. Analizamos **más de 32.000 ejecuciones** en seis categorías de inversión y tres motores. La evolución de enero a septiembre de 2026 se leyó por producto, perfil y motor.

| Qué medimos | Qué observamos |
| --- | --- |
| Fondos de inversión para el inversor conservador estratégico | El índice de visibilidad del panel agregado pasó de 100 a 178, un **aumento relativo del 78 %**. En ese mismo segmento, la visibilidad subió un **54 % en ChatGPT** y un **29 % en Gemini**. |
| Fondos de inversión en ChatGPT, todos los perfiles | Renta 4 Banco ganó un **36 % de visibilidad**. La mediana del grupo de bancos tradicionales bajó un **19 %** y la de neobancos y especialistas digitales, un **11 %**. |
| Bróker para el inversor activo digital | La visibilidad en Gemini subió un **30 %**. Para este perfil trabajamos aspectos como la operativa, los costes y el acceso a mercados. |

También medimos qué información apoyaba las respuestas. Durante el seguimiento, las apariciones de la **AI Info Page** del banco como fuente se multiplicaron por **cuatro**, especialmente en Google AI Overviews. [Ver el caso de éxito completo de Renta 4 Banco](https://www.pixelclip.es/casos-de-exito/renta-4-visibilidad-en-ia).

Para aplicar CITADA a tu proyecto, empieza por una combinación de producto y buyer persona importante para el negocio. Mantén ese grupo de preguntas en cada ronda y usa los resultados para guiar las decisiones sobre contenido, fuentes y seguimiento. [Consultar el método CITADA de Pixelclip](https://www.pixelclip.es/v3/metodo-citada).
