# Propuesta detallada del proyecto - Halo of War

## 1. Introducción

### 1.1 Objetivo

El objetivo del trabajo es desarrollar un videojuego en red de acción-aventura en 2D para PC, con una vista *top-down*. Está inspirado en el estilo visual y narrativo de Halo y God of War, combinando elementos de cada universo.

El juego toma como base las mecánicas principales de Enter The Gungeon, especialmente su sistema de disparos y esquiva tipo *bullet hell*, adaptándolas a dos personajes (que serán controlados en diferentes computadoras) con estilos de combate diferentes:

- **Master Chief (Halo):** combate con armas de fuego.
- **Kratos (God of War):** combate cuerpo a cuerpo con espadas.

Las dinámicas de juego variarán según los niveles. Por ejemplo, se podrá pasar de combatir en una superficie terrestre a luchar en naves, manteniendo siempre la misma perspectiva *top-down*.

El juego se desarrolla sobre su propia historia, completando misiones y niveles para avanzar en ella, a modo de campaña.

Este videojuego será programado en Java, utilizando la versión 8 actualización 431, e integrará el framework LibGDX en su versión 1.12.1.

El propósito del proyecto es desarrollar un videojuego completo (con su historia, mecánicas y estilo visual adaptados a la misma), implementando LibGDX para:

- Renderizado 2D.
- Gestión de colisiones.
- Gestión del input.
- Implementación de la perspectiva *top-down*.
- Gestión de audio.
- Administración de pantallas (menú principal, menú de pausa, etc.).

El desarrollo se llevará a cabo mediante los conocimientos adquiridos en la materia y el aprendizaje autónomo. Se espera concretar el proyecto con los objetivos propuestos, dando como resultado un videojuego funcional, atractivo y alineado con las expectativas planteadas en su fase de desarrollo.

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/7925199d-019a-42d7-bc42-a4b20533aeed" />


**Figura 1.** Imagen del juego Enter The Gungeon.

**Gameplay:** https://www.youtube.com/watch?v=m87x4UN1lsk&t=1767s


### 1.2 Alcance

El alcance del proyecto "Halo of War" involucra la creación del juego utilizando las tecnologías mencionadas, incluyendo tanto la versión de un jugador como la versión multijugador (en red).

En términos de contenido y funcionalidades, el alcance se define de la siguiente manera:

#### 1.2.1 Alcance Deseable

El videojuego incluirá un mapa abierto de exploración, donde se podrán acceder a las diferentes misiones para avanzar con la historia.

Se podrá interactuar con ciertos personajes que se encuentren por el mapa, quienes brindarán información al jugador. También se agregará una especie de tienda para poder mejorar el equipamiento del Master Chief, y para Kratos, cada vez que se derrote a un jefe, se obtendrá un objeto adicional respectivo a cada jefe según el lore del juego tradicional de God of War 3 (explicados más adelante), que ayudará a avanzar en la historia.

A medida que se avance en la historia, se desbloquearán nuevas zonas en el mapa, que el jugador podrá explorar y utilizar para continuar con la historia.

El juego tendrá cinemáticas que podrán presentarse en distintos momentos, como al inicio de los niveles.

Esto permitiría el desarrollo de diversos niveles extras (no pensados actualmente) en el juego, que se irán desarrollando justamente como extras, lo cual dará como resultado un juego más completo y único.

Además de completar las misiones principales, también existirán misiones secundarias mucho más cortas que las principales para desbloquear logros dentro del juego y, en ocasiones, ítems valiosos para el jugador.

Como se mencionó, existirán los logros que le darán ese sentido de rejugabilidad, además de las diferentes dificultades que tendrá el juego en sí (incluso pueden haber logros que tengan que ver con pasarse el juego en cierta dificultad).

El juego dispondrá de *power-ups*, los cuales les brindarán a los personajes ciertos beneficios:

- **Sobre-escudo:** Al activarse, se añadirá una barra de vida extra en los jugadores, la cual se desactiva hasta que el mismo se agote.
- **Camuflaje:** Hace invisibles a los personajes para los enemigos durante un tiempo determinado.
- **Escudo-burbuja:** Crea una esfera protectora temporal que hace a los jugadores inmunes a cualquier daño.

El videojuego contendrá diferentes modos de juego, los cuales se desbloquearán al terminar el modo historia:

- **Modo de Oleadas:** Los jugadores lucharán juntos contra oleadas de enemigos que cada vez serán más agresivas.
- **Modo JCJ:** Los jugadores pelearán hasta el mejor de 3.
- **Modo Jefes:** Los jugadores se enfrentarán contra el jefe que quieran combatir.

**Aclaración:** En estos modos de juego, los jugadores tendrán libertad para elegir el personaje que deseen usar. Además, estos modos de juego no cuentan en el progreso para las misiones secundarias.

Se dispondrá de un guía ubicado en el mapa que les explicará a los jugadores los controles y las funcionalidades de las herramientas de cada personaje cuando ellos quieran.

Al terminar el modo historia, se podrá acceder a un apartado que permite cambiar los aspectos de los personajes. Los mismos serán desbloqueados con ciertos logros del juego.

El juego incluirá:

- **Menú principal:** Lo que se visualizará al iniciar el juego.
- **Menú de pausa:** Como en cualquier juego, permitirá salir al menú principal, advirtiendo que se perderá el progreso por si no se guardó antes.

Por cada nivel, el juego guardará automáticamente.

#### 1.2.2 Alcance Mínimo

Se busca desarrollar para el alcance mínimo del proyecto:

**Mapa abierto:** Un solo mapa dividido en zonas bloqueadas y desbloqueables a medida que se avanza. Debe permitir la exploración libre, con acceso claro a las misiones principales para progresar en la historia.

**Misiones principales:** Secuencia de misiones que permita avanzar en la historia (mínimo 5). Las misiones deben estar conectadas con cinemáticas relacionadas con el momento actual del juego.

**Sistema básico para iniciar misión:** Acercarse a uno de los puntos que se indiquen en el mapa debe iniciar la misión y debe ser claro e intuitivo para el jugador.

**Los dos personajes jugables (Master Chief y Kratos):** Con combate funcional (cada uno con sus características) y sistema de mejora simple (tienda o ítems sueltos en el mapa). Power-ups básicos como sobre-escudo y camuflaje (pueden verse modificados, pero power-ups debe haber).

**Sistema de cinemáticas:** Escenas contextualizadas con el lore del juego por lo menos en:
- Inicio del juego.
- Transición a la zona final del juego.
- Final del juego.

**Al menos un modo desbloqueable post-historia:** Entre las opciones está el modo oleadas o jugador contra jugador.

**Sistema de logros básicos:** Mínimo de 5 logros. Pueden variar, pero los principales serían:
- Terminar el juego.
- Usar un power-up.
- Derrotar un jefe sin recibir daño.
- Completar una misión secundaria.
- Llegar a un total de 10 oleadas en el Modo de Oleadas.

**Personalización de los personajes:** Solo estética, activable al terminar la historia. Por lo menos 1 o 2 aspectos distintos por personaje, que se desbloquearán a medida que se completan los logros.

**Power-ups funcionales:** Mínimo 2. Pueden variar, pero principalmente se consideró:
- Sobre-escudo.
- Camuflaje.

**Misiones secundarias opcionales:** Cortas y simples, que otorguen una recompensa: ítem especial o monedas para la tienda.

**Interacción básica con NPCs:** Diálogos fijos que brinden:
- Contexto de historia.
- Instrucciones básicas.
- Tutorial sobre controles.

## 2. Temas a investigar

### 2.1 Bibliotecas y Frameworks Específicos para Desarrollo de Juegos

**LibGDX:** Investigar el uso del framework LibGDX para el desarrollo del juego, incluyendo el proceso de renderizado 2D, detección de colisiones, manejo de input, implementación de la perspectiva *top-down*, gestión de audio, administración de pantallas del juego y aspectos no contemplados.

### 2.2 Herramientas de Desarrollo y Plataformas de Despliegue

**Software Tiled:** Aprender lo necesario para la creación de mapas y niveles en 2D y ser capaces de implementarlo dentro del proyecto con LibGDX.

### 2.3 Assets para su Utilización en el Proyecto

**Gráficos y Sprites:** Investigar recursos y técnicas para crear o adquirir sprites y tilesets que se adapten al estilo visual del juego. Como pueden ser recursos de OpenGameArt.org, la idea es encontrar posibles diseños candidatos y realizar las modificaciones necesarias (explicado todo mejor en la propuesta de diseño).

**Animaciones:** Aprender a crear y gestionar animaciones de personajes y elementos dentro del juego.

### 2.4 Música y Efectos Sonoros

**Bancos de Sonido:** Identificar recursos donde se puedan obtener música y efectos sonoros libres de derechos o con las licencias adecuadas.

### 2.5 Propuesta de Diseño

**Diseño de cinemáticas:** Mayoritariamente, estas cinemáticas aparecerán al principio, a lo largo de las misiones y al final del juego.

La propuesta en esta área va a ser mediante prompts a determinadas IA, poder generar un molde básico de la idea que queremos representar. Cada una de las cinemáticas debe contener como mínimo una imagen para representar el lore actual del juego. Cada imagen va a tener su propio texto de los personajes que están hablando.

Este proceso lo aceleramos gracias a la IA y, en ocasiones, ajustaremos el diseño manualmente. A continuación, dejamos un ejemplo de lo propuesto. El diseño del texto va a ser remodelado a futuro, pero la idea general es la siguiente:

<img width="337" alt="image" src="https://github.com/user-attachments/assets/05da6316-bd05-4d5d-9dd0-ffdbb7b39da1" />


**Figura 2.** "Observan una playa invadida por criaturas del mar y patrullas Covenant, el primer combate."

*Notar cómo utilizamos las descripciones de los subniveles para generar con mayor precisión.*

**PNJs (Personajes No Jugables):** Con respecto a los diseños de estos personajes, utilizaremos herramientas que generan plantillas de personajes, como por ejemplo: Link de plantilla de personaje.

La idea sería poder generar en abundancia personajes para que se genere una variedad sin perder un tiempo excesivo en el diseño de estos.

<img width="292" alt="image" src="https://github.com/user-attachments/assets/12542217-a2c0-46da-ab37-4362d72fd810" />


**Figura 3.** Ejemplos que sacamos de otro lugar de lo que podría llegar a hacerse o algo similar.

**Personajes principales y enemigos:** Para los demás diseños de personajes, como Kratos y Master Chief, además de enemigos y jefes, es donde mayor tiempo nos va a consumir en tema de diseño. Sin embargo, tenemos un plan para acelerar procesos y que aun así lleguemos bien. El plan es el siguiente:

Primero definimos aproximadamente la cantidad de personajes que va a haber e hicimos un listado:

1. Kratos.
2. Master Chief.
3. Enemigos de Halo:
   - Grunts.
   - Elites.
   - Jackals.
   - Hunters.
   - Yanme.
4. Jefes:
   - Helios.
   - Poseidón.
   - Hades.
   - Zeus.
   - Hermes.

Luego, como segundo paso, pensar y probar prompts que funcionen bien para generar un estilo aproximado de los personajes con IA. Probaremos también si puede generar una serie de sprites del personaje.

Como tercer paso, se pasará a revisión manual cada uno de los diseños y nos encargaremos de realizar las modificaciones correspondientes para que se adapten a lo que queremos mostrar.

A partir de eso, creamos con herramientas de diseño pixel art los sprites faltantes.

No serán más de 15 los enemigos que vamos a tener que trabajar para esta parte.

**Texturas/Entorno y Objetos del juego:** Se pensó y llegó a la conclusión de utilizar como base diseños ya hechos de páginas como OpenGameArt.org, ya que las que son de estilo medieval pueden encajar bien con el diseño visual de nuestro juego. En caso de notar que se le puede hacer una modificación para que se adapte bien, lo haremos.

Se adjuntan posibles ideas que ya se investigaron, pero que estamos en proceso de elección:

- Idea 1.
- Idea 2.
- Idea 3.
- Idea 4.

### 2.6 Gestión del Proyecto

**Control de Versiones:** Aprender a usar sistemas de control de versiones como Git para gestionar el código fuente del proyecto. Almacenar todo el código de las distintas versiones en un repositorio de GitHub.

**Panel de seguimiento de tareas:** Utilizar a lo largo del proyecto una herramienta de seguimiento de tareas que nos sirva para marcar lo que llevamos hecho del proyecto y lo que falta para una mejor gestión y organización del proyecto entero.

Herramientas como Trello, plantillas de Excel o incluso desarrollar nuestra propia herramienta de organización basada en los requerimientos generales que puedan llegar a tener este tipo de proyectos basados en juegos.

## 3. Descripción de la propuesta

### 3.1 Concepto y Trama del Juego

En los confines del vacío, donde el tiempo no tiene dominio, existe una entidad suprema conocida como Astroth. Un ser con un poder inigualable que lo hace capaz de todo.

Desde su trono estelar, Astroth contemplaba los mundos con un vacío en la mirada, buscando algo que llamara su atención, pero nunca encontraba nada.

Fue entonces cuando una idea surgió, brillante y demente: fusionar dos de los universos más poderosos jamás creados.

Así, fijó su mirada en dos realidades opuestas: el salvajismo mitológico de God of War y la guerra tecnológica de Halo. Dos mundos incomparables... hasta ahora.

Movido por su deseo de caos y asombro, Astroth rasgó el tejido de la realidad y abrió un portal entre dimensiones, una brecha sostenida por su voluntad divina.

El colapso comenzó. Cielo y tierra se rompieron. Las estrellas temblaron.

Ese portal sería conocido como: **El Halo of War**, el nexo prohibido entre mundos, donde dioses, soldados y alienígenas lucharán por el dominio de un universo recién nacido.

### 3.2 Vista y Aspecto Gráfico

"Halo of War" se presentará con una vista cenital (*top-down*), similar a la utilizada en Enter the Gungeon.

Los jugadores observan el entorno por encima y esta será la misma perspectiva para el combate (explicado más adelante).

Los gráficos serán en 2D, con un estilo *pixel art*. La ambientación del juego debe ser similar a la de God of War, pero incluyendo elementos del mundo de Halo para conseguir esa mezcla y sensación de universos corrompidos.

<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/e655539f-f166-432c-a5df-f43f56abad13" />


**Figura 4.** Aspecto gráfico del juego.

### 3.3 Controles del Juego

- **Movimiento:** Las teclas W, A, S y D para mover al personaje en las cuatro direcciones.
- **Interacción:** La tecla E permitirá interactuar con las personas del mapa, recolectar ítems encontrados en el mapa, entrar a lugares (como a una tienda) y acceder a misiones cuando los jugadores estén ubicados en las zonas de niveles.
- **Inventario:** La tecla I permitirá acceder al inventario.
- **Ataque:** Para atacar se utilizará el clic izquierdo, y para mover la dirección hacia donde vas a atacar se utilizará el propio mouse, moviéndolo hacia los enemigos que deseas derribar con un alcance limitado. La mecánica de combate se explicará más adelante.
- **Menú de Pausa:** La tecla Esc abre el menú de pausa, permitiendo acceder a opciones de configuración, guardar el juego, etc.
- **Mapa:** La tecla M muestra el mapa en el que estás (por ejemplo, el del nivel 1), mostrando las zonas desbloqueadas y las zonas bloqueadas en gris.

**Casos especiales:**

- **Modo un jugador:** Se agrega la funcionalidad de poder alternar entre los dos personajes según se lo necesite. Se hará con la tecla C, que tendrá un *cooldown* de 5 segundos.

### 3.4 Mecánicas de Juego

**Recolección de Ítems:** Los jugadores pueden recoger ítems que se encuentran en el mapa, los cuales serán almacenados en el respectivo inventario.

**Exploración:** El mapa está construido y diseñado para ambientar al jugador en una especie de mundo corrompido por la mezcla entre los dos juegos.

La exploración por este mundo refuerza más esa idea de juego de aventura: un mundo abierto que no solo se centra únicamente en seguir estructuradamente la historia, sino que el usuario tiene la libertad de explorar sus alrededores. Esto, como ya fue mencionado, trae recompensas si encuentra ítems o accede a misiones secundarias que luego se verán recompensadas con power-ups o monedas para comprar cosas en la tienda.

**Combate:** Los jugadores van a pelear contra enemigos sacados directamente de Halo y jefes de God of War, introduciendo este sentido de juego de acción.

La mecánica de combate es la siguiente:

- El jugador que controle a Kratos ataca cuerpo a cuerpo, infligiendo mucho daño.
- El jugador que controle a Master Chief utilizará un arma de fuego, disparando secuencialmente a los enemigos.

La dirección de ataque se basa en dónde se coloque el puntero del mouse, dando así una dificultad al juego de tener que apuntar bien si estás con Master Chief (siempre desde una vista *top-down* y con un alcance máximo establecido) o dirigir bien tus ataques con tu espada siendo Kratos.

**Multijugador:** El juego está pensado principalmente para ser jugado de a dos, cada uno en su computadora.

Uno creará la *lobby* y el otro se deberá unir mediante un código que se generará al estilo PARTY. Una vez llena la sala (2/2), el host de la party debe iniciar la partida.

Los datos se deben guardar en la computadora del host. Se podrá retomar el progreso cuando se desee, uniéndose los jugadores nuevamente.

**Un solo jugador:** Se podrá también jugar de a un jugador, con la característica de que las mecánicas de juego cambian un poco (explicado en la sección de casos especiales en controles de juego).

De esta manera, el jugador va a tener las mismas posibilidades y herramientas para progresar en la historia sin el jugador 2, dando esa flexibilidad al juego y sin limitarlo a dos jugadores, ya que podrá controlar a los dos personajes, no en simultáneo, sino alternándolos.

Se adjunta un video donde se explica lo que vamos a hacer:

**Video de ejemplo (minuto 01:00 hasta 01:24):** https://www.youtube.com/watch?v=h5LWXMrnWCE

**Autoguardado:** El autoguardado se ejecutará cuando se complete un nivel, porque se considera que es un avance significativo y es necesario guardar. Igualmente, el usuario siempre podrá elegir guardar desde el menú de pausa.

**Control de inventario:** El jugador o los jugadores van a poder controlar el inventario de los personajes y equipar lo que sea necesario para el próximo combate. Por ejemplo, Kratos podrá cambiar de armas. También se podrán gestionar los ítems que se compren en la tienda (explicado más adelante).

**Economía del jugador:** Obtendrá monedas al completar misiones principales y secundarias, y podrá comprar ítems de la tienda con ellas.

### 3.5 Reglas y Objetivos

**Exploración:** Se enfatiza mucho en la exploración, ya que es el núcleo principal del juego junto a las peleas en los niveles. Deseamos que el mapa abierto permita esa mini exploración, aunque sea algo mínimo, pero que esté y que se logre complementar con los niveles en sí.

**Misión Principal y Secundarias:** Completar misiones para avanzar en la trama, desbloquear nuevas áreas y mejorar las estadísticas de los personajes.

**Misiones puzzles:** Sería importante la colaboración de los dos personajes.

**Misiones de acción:** Donde habrá que pelear contra enemigos.

### 3.6 Diseño de Niveles y Mapas

Se presentan las ideas principales de cada una de las misiones, que sirven como hilo conductor para estructurar el juego en sí.

Con esto ya podemos pensar los elementos que va a tener cada fase. Es una idea general de cómo van a ser las cosas, pero no con exactitud. La intención es que cumplan con las funciones mencionadas: combates, puzles y peleas contra jefes.

#### Nivel 1 – "EL DILUVIO DEL OLIMPO"

**Objetivo:** Derrotar a Poseidón y destruir el canal dimensional entre el mar y el espacio Covenant.

**Subniveles:**

1. **1.1 La Costa Perdida**

   Observan una playa invadida por criaturas del mar y patrullas Covenant: el primer combate.

2. **1.2 Templo Sumergido**

   Puzzle y combate dentro del santuario de Poseidón inundado.

3. **1.3 El Trono Abisal**

   Batalla contra Poseidón, quien ha fusionado su poder con tecnología alienígena.

#### Nivel 2 – "INFIERNO DE ACERO"

**Objetivo:** Destruir el pacto entre Hades y los líderes del Covenant.

**Subniveles:**

1. **2.1 Entrada al Tártaro**

   Puzzle en un cementerio de naves y almas.

2. **2.2 Río Estigia de Fuego**

   Plataformas móviles y enemigos fantasmales mezclados con unidades Covenant.

3. **2.3 Trono de Hades**

   Combate contra Hades en un entorno infernal y mecanizado.

#### Nivel 3 – "SOL SANGRIENTO"

**Objetivo:** Impedir que el Covenant convierta a Helios en un arma de destrucción masiva.

**Subniveles:**

1. **3.1 Ruinas del Amanecer**

   Puzzles en una ciudad griega destruida, bajo ocupación Covenant.

2. **3.2 Sala del Prisma**

   Jefes intermedios: Hunters solares con núcleo de energía de Helios.

3. **3.3 Rescate Oscuro**

   Batalla final en el aire contra Helios y naves Covenant.

#### Nivel 4 – "CARRERA HACIA EL FIN"

**Objetivo:** Detener a Hermes antes de que entregue coordenadas multiversales al Covenant.

**Subniveles:**

1. **4.1 Ciudad Rota**

   Puzzle y escenario veloz, persecución de Hermes por zonas colapsadas.

2. **4.2 Estación Dimensional**

   Zona futurista tomada por Covenant, donde habrá enemigos veloces y débiles.

3. **4.3 Batalla Relámpago**

   Hermes usa su velocidad y dispositivos Covenant para dar el combate final.

#### Nivel 5 – "RAYO FINAL"

**Subniveles:**

1. **5.1 Ascenso al Olimpo Prohibido**

   Puzzle: Kratos y el Jefe suben por una estructura mitad montaña, mitad nave alienígena.

2. **5.2 Salón de las Convergencias**

   Puerta previa al trono de Zeus, repleta de trampas dimensionales.

3. **5.3 Dios Supremo**

   Batalla final contra Zeus, fusionado con tecnología del Covenant, cambiando de fases y aumentando su poder.

### 3.7 Personajes y Elementos del Juego

#### 3.7.1 Personajes

**Personajes Jugables:** Los jugadores pueden elegir entre jugar con Kratos y el Jefe Maestro. Cada personaje ofrece una experiencia de juego distinta basada en su estilo de combate y trasfondo narrativo:

- **Kratos:** Personaje mitológico de combate cuerpo a cuerpo y corta distancia. Él usará como sus armas principales las Espadas del Caos. Este obtendrá diversos objetos al pasar de nivel que le ayudarán durante el desarrollo del juego.
- **Jefe Maestro (Master Chief):** Personaje equipado con armamento futurista de combate de largo alcance, con escudos de energía, armas de fuego y granadas. Este evolucionará su equipamiento, dándole poderes mitológicos que lo ayudarán durante el desarrollo del juego.

<img width="160" alt="image" src="https://github.com/user-attachments/assets/59cb6b1d-68e6-4d88-94c4-a8059509b3f3" />


**Figura 5.** Posible selección de personaje cuando se arranque una nueva partida en el caso de hallarse en multijugador.

**PNJs (Personajes No Jugables)**

- **Marines:** Personajes aliados que nos ayudarán a enfrentarnos a los enemigos. Se encuentran armados y equipados con utilidades humanas.
- **Covenant:** Personajes hostiles que se encontrarán numerosas veces en enfrentamientos. Se encuentran armados y equipados con utilidades alienígenas. Algunos de estos se verán adaptados a su entorno (nivel).
- **Bestias mitológicas:** Personajes hostiles que se encontrarán numerosas veces en enfrentamientos. Tendrán habilidades y/o recursos respectivamente de donde provengan.
- **Guía:** Será un personaje que se encontrará en el mapa principal y que nos ayudará brindando tutoriales acerca de diferentes temas.
- **Aldeanos:** Personajes que encontraremos en el mapa principal, con los que interactuaremos teniendo diálogos.

#### 3.7.2 Elementos del Juego

**Armas**

- **Arma de fuego (Master Chief):** Arma de largo alcance que dispara proyectiles con precisión y velocidad. Esta podrá ser mejorada/evolucionada.
- **Granada (Master Chief):** Explosivo de corto alcance usado para causar daño en área. Esta podrá ser mejorada/evolucionada.
- **Espadas del Caos (Kratos):** Armas encadenadas de combate cuerpo a cuerpo.
- **Garras de Hades (Kratos):** Permiten invocar criaturas del inframundo como ataques especiales.
- **Cabeza de Helios (Kratos):** Ciega enemigos momentáneamente.
- **Botas de Hermes (Kratos):** Permiten correr a gran velocidad y aumentar la agilidad.

**Ítems Recogibles**

**Power-ups:** Estas serán utilidades que brindarán efectos que ayuden en el combate a ambos jugadores a la hora de ser recogidos:

- **Sobre-escudo:** Al activarse, se añadirá una barra de vida extra en los jugadores, la cual se desactiva hasta que el mismo se agote.
- **Camuflaje:** Hace invisibles a los personajes para los enemigos durante un tiempo determinado.
- **Escudo-burbuja:** Crea una esfera protectora temporal que hace a los jugadores inmunes a cualquier daño.

**Ítems de la tienda**

**Mejoras del arma y granada del Jefe Maestro:** Estas mejoras proporcionan avances en la jugabilidad del Jefe. Tanto el arma como la granada recibirán evoluciones que les darán distintos poderes.

Por ejemplo:
- Una mejora al arma que haga que dispare balas de fuego.
- Una mejora en la granada que haga que esta genere una zona venenosa.

**Boosters:** Aquí se presentan diferentes ítems como pociones de salud, velocidad, daño, etc. Estas afectarán al jugador en el momento en que las use.

## 4. Aportes

El desarrollo del proyecto "Halo of War" aporta características únicas al combinar dos juegos y formar una historia fantástica. A continuación, se detallan las aportaciones que lo hacen único:

### 4.1 Fusión de Universos

Una de las principales aportaciones es la integración de dos universos populares —Halo y God of War— en una sola historia.

Esta fusión permite explorar nuevas dimensiones de los personajes, conflictos y escenarios, generando una historia original que respeta la esencia de ambas franquicias mientras propone una aventura completamente nueva.

### 4.2 Enriquecimiento de la Jugabilidad

"Halo of War" propone una jugabilidad híbrida que toma lo mejor del combate estratégico a distancia de Halo y lo combina con el combate cuerpo a cuerpo visceral y cinematográfico de God of War.

Esta mezcla ofrece una experiencia de juego dinámica, fluida y variada, rompiendo la monotonía de un solo estilo de juego.

### 4.3 Innovación en el Diseño de Niveles y Enemigos

El diseño de niveles y enemigos se ve enriquecido al fusionar mecánicas y criaturas de ambos mundos.

Se crean desafíos que requieren tanto estrategia táctica como precisión en el combate cuerpo a cuerpo, generando así enemigos híbridos que obligan al jugador a adaptarse constantemente.

### 4.4 Estética Visual y Ambientación Épica

El juego mezcla la estética futurista y tecnológica de Halo con la atmósfera mitológica, oscura y mística de God of War, logrando escenarios únicos que combinan estructuras tecnológicas con templos antiguos, campos de batalla con ruinas míticas y enemigos biomecánicos con criaturas divinas.

<img width="1140" alt="image" src="https://github.com/user-attachments/assets/70f5ba09-3210-457c-b2a5-83960fe63e00" />
