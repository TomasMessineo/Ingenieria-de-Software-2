# Resumen Teoría - Ingeniería de Software 2 | Clase 1

**Proceso de Software:** Conjunto de actividades interrelacionadas y sus resultados asociados que, en conjunto, tienen como fin producir un producto de software.

**Modelo de Proceso:** Representación abstracta y simplificada de un proceso de software. Permite entender, comunicar y razonar sobre cómo se desarrolla el software sin necesidad de describir cada detalle de implementación.

---

## Comunicación

La comunicación es considerada el proceso más importante en la interacción humana. Es tanto una necesidad personal como la herramienta más poderosa para construir y compartir la realidad entre personas.

Las personas nos comunicamos de forma permanente a través de dos canales:
- **Comunicación verbal:** el contenido explícito de lo que decimos con palabras.
- **Comunicación no verbal:** los mensajes que transmitimos mediante nuestra actitud, gestos, expresiones y comportamiento general.

Ambos canales actúan en simultáneo y se complementan. Ignorar uno de ellos implica perder parte del mensaje.

---

## Elicitación de Requisitos

**Elicitación:** Proceso sistemático de adquirir todo el conocimiento relevante necesario para producir un modelo de requerimientos de un dominio de problema. En términos simples, es la etapa en la que el equipo de desarrollo "extrae" información del cliente y los usuarios para entender qué necesitan que haga el sistema.

### Objetivos de la Elicitación

- Comprender el **dominio del problema** para poder comunicarse fluidamente con clientes y usuarios, y entender sus necesidades reales.
- Conocer el **sistema actual**, ya sea manual o informatizado, para identificar sus limitaciones y oportunidades de mejora.
- Identificar las **necesidades explícitas e implícitas** de clientes y usuarios, así como sus expectativas respecto al sistema a desarrollar.

> Las necesidades implícitas son aquellas que el usuario da por sentadas y no menciona espontáneamente, pero que esperará encontrar en el sistema.

### Técnicas de Elicitación

#### Muestreo de documentación, formularios y datos existentes

Una fuente valiosa de información es la documentación que ya existe en la organización. Solicitarla permite conocer el historial que originó el proyecto y entender el contexto antes de hablar con las personas.

Tipos de documentos útiles:
- **Organigramas:** permiten identificar al propietario del sistema y a los usuarios clave.
- **Memos, notas internas y minutas:** reflejan decisiones y comunicaciones previas.
- **Registros contables:** revelan flujos de información y procesos críticos.
- **Solicitudes de proyectos de sistemas de información anteriores:** ayudan a entender qué se intentó hacer antes y por qué.

#### Observación del ambiente de trabajo

El analista adopta el rol de observador de las personas y actividades para aprender cómo funciona el sistema en la práctica. Muchas veces lo que las personas hacen difiere de lo que dicen que hacen, por lo que la observación directa es invaluable.

Lineamientos para una buena observación:
- Determinar **quién y cuándo** será observado.
- Obtener el **permiso** de la persona y explicarle el motivo de la observación.
- Mantener un **bajo perfil** para no alterar el comportamiento natural.
- **Tomar notas** detalladas de lo observado.
- **Revisar las notas** con la persona apropiada para validar lo registrado.
- **No interrumpir** a la persona mientras realiza su trabajo.

#### Visitas al sitio

Consiste en visitar el lugar de trabajo del cliente u organizaciones similares para:
- Investigar el dominio del problema en su contexto real.
- Identificar **patrones de soluciones**: si otra organización tuvo el mismo problema, puede que ya exista una solución aplicable.
- Complementar con fuentes externas: revistas especializadas, búsquedas en internet, consulta con otras organizaciones.

#### Entrevistas

Son una de las técnicas más utilizadas. Antes de llevar a cabo una entrevista con un cliente, es fundamental prepararse adecuadamente:

- **Leer los antecedentes:** revisar la información previa disponible para llegar con contexto.
- **Prestar atención al lenguaje:** asegurarse de compartir el vocabulario con el entrevistado, evitando tecnicismos innecesarios o malentendidos.
- **Establecer objetivos:** definir con claridad qué se espera obtener de la entrevista.
- **Seleccionar entrevistados:** elegir cuidadosamente a las personas más adecuadas según el objetivo.
- **Planificar la entrevista:** organizar los aspectos logísticos (lugar, horario, duración).
- **Preparar preguntas:** diseñar preguntas efectivas, neutrales y que no induzcan respuestas.
- **Definir un guión:** estructurar el orden y flujo de la entrevista para aprovechar bien el tiempo.

Según su estructura, las entrevistas pueden ser:
- **Inductivas (piramidal):** se comienza con preguntas específicas y se avanza hacia lo general.
- **Deductivas (embudo):** se comienza con preguntas generales y se va cerrando hacia lo específico.
- **Combinadas (diamante):** combinan ambos enfoques, comenzando de forma específica, ampliando y volviendo a cerrar.

#### Otras técnicas

- **JRP (Planeación Conjunta de Requerimientos):** técnica estructurada que reúne a desarrolladores, usuarios y clientes para definir los requerimientos de forma colaborativa.
- **Brainstorming:** técnica de generación de ideas en la que se alienta a los participantes a proponer la mayor cantidad posible de ideas en poco tiempo, sin análisis ni crítica hasta que se agoten las propuestas. Favorece la creatividad y la participación.

---

## Requerimientos

**Requerimientos funcionales:** Definen el comportamiento del sistema, es decir, qué tareas debe realizar y cómo debe responder ante determinadas entradas o situaciones.

**Requerimientos no funcionales:** Describen atributos de calidad del sistema, como el rendimiento, la seguridad, la usabilidad o la portabilidad. No describen *qué* hace el sistema, sino *cómo* lo hace o bajo qué condiciones debe operar.

---

### Especificación del Sistema (ConOps) — IEEE Std. 1362-1998

El documento de especificación del sistema, también conocido como **ConOps** (*Concept of Operations*), está dirigido a los usuarios y describe las características del sistema propuesto **desde su punto de vista**.

Su propósito es servir como medio de comunicación entre la parte cliente y la parte desarrolladora, recogiendo de forma cualitativa y cuantitativa la visión general del sistema que ambas partes comparten.

El estándar **IEEE 1362** proporciona un formato y contenidos sugeridos para elaborar estas descripciones. No impone técnicas específicas, sino que ofrece lineamientos generales y define los elementos mínimos que debe contener el documento. El usuario puede incorporar elementos adicionales según las necesidades del proyecto.

---

### Requerimientos del Software (SRS) — IEEE Std. 830-1998

El documento de especificación de requerimientos de software, conocido como **SRS** (*Software Requirements Specification*) o **ERS**, especifica las funciones que debe cumplir un producto de software en un determinado entorno.

Puede ser elaborado por representantes del equipo de desarrollo, del cliente, o —lo más recomendable— por ambas partes en conjunto.

#### Aspectos clave del SRS

- **Alcance:** Brindar una colección de buenas prácticas para escribir especificaciones de requerimientos. Describe los contenidos y cualidades que debe tener un buen SRS.
- **Naturaleza:** Es una especificación para un producto de software particular, redactada por uno o más representantes del equipo de desarrollo y/o del cliente.
- **Ambiente:** El software puede ser un sistema completo o parte de uno mayor. En este último caso, el SRS debe declarar las interfaces entre el sistema y su software, y especificar qué funciones externas se requieren.

#### Características de un buen SRS

| Característica | Descripción |
|---|---|
| **Correcto** | Cada requisito declarado está efectivamente presente en el software. |
| **No ambiguo** | Cada requisito tiene una única interpretación posible. |
| **Completo** | Reconoce cualquier requisito externo impuesto por la especificación del sistema. |
| **Consistente** | No contradice otros documentos del nivel superior, como la especificación de requerimientos. |
| **Priorizado** | Los requerimientos están ordenados según su importancia relativa. |
| **Comprobable** | Existe un proceso mediante el cual una persona o máquina puede verificar que el software cumple cada requisito. **Todo requisito ambiguo es, por definición, no comprobable.** |
| **Modificable** | Su estructura y estilo permiten realizar cambios de forma fácil, completa y consistente. |
| **Trazable** | El origen de cada requerimiento es claro, y es posible seguirlo tanto hacia atrás (hacia su origen) como hacia adelante (hacia desarrollos futuros). |

#### Consideraciones para un buen SRS

- **Preparación conjunta:** El SRS debe elaborarse con la participación de todas las partes para lograr un acuerdo genuino.
- **Evolución:** Debe evolucionar junto con el software, registrando los cambios realizados, sus responsables y su aprobación.
- **Prototipos:** El uso de prototipos es una práctica frecuente para validar y precisar los requerimientos durante su definición.
- **Diseño incorporado:** Puede incluir atributos o funciones externas al sistema, especialmente las que describen cómo interactúan los subsistemas entre sí.
- **Requerimientos incorporados:** Los detalles particulares de los requerimientos se anexan como documentos externos (casos de uso, plan de proyecto, plan de aseguramiento de la calidad, etc.).

#### Estructura del SRS

**1. Introducción**
- **1.1 Propósito:** Define el propósito del documento y especifica a quién va dirigido.
- **1.2 Alcance:** Asigna un nombre al futuro sistema, describe qué hará y qué no hará, y detalla los beneficios, objetivos y metas esperados.
- **1.3 Referencias:** Lista completa de todos los documentos mencionados o utilizados, identificados por título, número de reporte, fecha y fuente.

**2. Descripción General**

Describe los factores generales que afectan al producto y sus requerimientos, sin declarar requerimientos específicos (eso se hace en la sección 3). Incluye:

- **2.1 Perspectiva del producto:** Si el producto es autónomo, se declara como tal. Si es parte de un sistema mayor, se relacionan los requerimientos de ese sistema con la funcionalidad del software y se identifican sus interfaces.
- **2.2 Funcionalidad del producto:** Resumen organizado de las funciones del sistema. Puede incluir gráficos que reflejen relaciones entre funciones, siempre que no representen el diseño del sistema.
- **2.3 Características de los usuarios:** Descripción del perfil de los usuarios previstos: nivel educativo, experiencia y especialización técnica.
- **2.4 Evoluciones previsibles del sistema:** Requerimientos que se implementarán en versiones futuras del sistema.

**3. Requisitos No Funcionales**

Contiene los requerimientos no funcionales con el nivel de detalle suficiente para que los diseñadores puedan diseñar el sistema y los auditores puedan verificar su cumplimiento.

- **3.1 Requisitos de rendimiento:** Requerimientos relacionados con la carga esperada del sistema (número de terminales, usuarios simultáneos, tiempos de respuesta, etc.). Deben ser **mensurables**: por ejemplo, "el 95% de las transacciones deben completarse en menos de 1 segundo", en lugar de "los operadores no deben esperar".
- **3.2 Seguridad:** Especificaciones para proteger el software ante accesos no autorizados, usos indebidos, sabotajes o modificaciones maliciosas o accidentales. Puede incluir: técnicas criptográficas, registros de actividad (*logs*), restricciones de comunicación entre módulos, y comprobaciones de integridad de información crítica.
- **3.3 Portabilidad:** Atributos que debe presentar el software para facilitar su traslado a otras plataformas o entornos. Puede incluir porcentaje de componentes dependientes del servidor, lenguaje de programación utilizado por su portabilidad, compilador o sistema operativo elegido, entre otros.

**4. Mantenimiento**

- Identificación del tipo de mantenimiento necesario.
- Especificación de quién debe realizarlo (usuarios o un desarrollador externo).
- Especificación de cuándo debe realizarse (por ejemplo, generación de estadísticas de acceso semanales y mensuales).

**5. Apéndices**

Contiene información relevante para el SRS que no forma parte del cuerpo principal del documento. Por ejemplo: casos de uso, historias de usuario, diagramas complementarios.

---

## Comunicación del Proyecto — Elevator Pitch

Un **Elevator Pitch** es una presentación breve —aproximadamente un minuto— diseñada para comunicar una idea o proyecto de forma clara, concisa y diferenciadora. El nombre hace referencia a la idea de poder explicar tu proyecto durante el tiempo que dura un viaje en ascensor.

### Estructura sugerida

1. **Apertura impactante:** comenzar con una afirmación sorprendente o una pregunta que capture la atención e introduzca el problema o necesidad en el mercado.
2. **Presentación:** contar quién eres e introducir el proyecto.
3. **Problema:** explicar el problema o necesidad que el proyecto viene a resolver.
4. **Solución:** describir cómo el proyecto resuelve ese problema y qué lo hace único.
5. **Propuesta de valor:** explicar cuál es el beneficio principal que obtiene el público objetivo.
6. **Diferencial:** argumentar por qué este proyecto es la mejor opción disponible.
7. **Llamada a la acción:** cerrar invitando a la audiencia a participar, invertir o continuar la conversación.

### Tips para elaborar el guión

1. **Investigación:** conocer a la audiencia y adaptar el mensaje a sus intereses y lenguaje.
2. **Estructuración:** organizar la información de forma lógica y progresiva.
3. **Claridad:** evitar tecnicismos para facilitar la comprensión por parte de cualquier oyente.
4. **Ejemplos:** incorporar cifras concretas y casos prácticos para dar credibilidad al discurso.
5. **Ensayo:** practicar repetidamente y ajustar el discurso según la retroalimentación obtenida.
6. **Control del tiempo:** mantener la presentación dentro del tiempo estimado sin apresurarse ni extenderse.

### Presentación oral en vivo

Para que una presentación oral sea efectiva, es necesario trabajar sobre cuatro aspectos clave:

- **Lenguaje corporal y entonación:** la postura, los gestos y la variación en la voz refuerzan el mensaje verbal.
- **Adaptabilidad:** ajustar el discurso en tiempo real según las reacciones de la audiencia.
- **Claridad en el mensaje:** asegurarse de que la idea principal quede siempre bien definida.
- **Demostración de compromiso:** transmitir convicción y entusiasmo genuino por el proyecto.

### Tips adicionales para el video grabado

**Comunicación no verbal:**
- Sonreír transmite confianza y genera una mejor conexión con quien mira el video.
- Usar los dedos para enumerar ideas o puntos importantes ayuda a estructurar visualmente el mensaje.
- Acompañar el relato con movimientos de manos refuerza y complementa lo que se está diciendo.

**Comunicación verbal:**
- Variar el énfasis en la voz permite resaltar los puntos más importantes y mantener la atención.
- Es importante analizar en qué momentos conviene modificar el tono de voz y en cuáles resulta más efectivo apoyarse en gestos no verbales.
