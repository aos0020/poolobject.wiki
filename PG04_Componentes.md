## Descripción de componentes del proyecto

### Proyecto seleccionado: [ByteLegend](https://github.com/ByteLegend/ByteLegend)

### Descripción general:

**ByteLegend** es un proyecto de código abierto que tiene como objetivo enseñar fundamentos de sistemas y programación a través de un juego interactivo. Se trata de un videojuego educativo en el que el jugador avanza resolviendo retos relacionados con el sistema operativo, redes, ensamblador, compiladores, entre otros.

El juego está desarrollado en **Java** y utiliza una arquitectura orientada a objetos, lo que lo hace adecuado para el análisis de defectos de diseño utilizando métricas OO.

### Motivos de elección:

- **Adecuación al lenguaje requerido (Java):** El código fuente está completamente desarrollado en Java, lo que permite aplicar sin restricciones las herramientas y métricas orientadas a objetos exigidas por la práctica.
- **Proyecto activo y mantenido:** ByteLegend tiene una actividad reciente en el repositorio, lo que garantiza que se trata de un proyecto en uso y que sigue buenas prácticas modernas de desarrollo.
- **Dominios múltiples:** Al tratarse de un juego educativo, el proyecto presenta diferentes dominios lógicos (motor de juego, interfaz gráfica, lógica educativa, etc.), lo que facilita la detección de defectos en diferentes tipos de componentes.
- **Tamaño manejable:** Su tamaño es adecuado para un análisis detallado dentro del tiempo disponible para la práctica. No es ni excesivamente grande ni trivial.
- **Valor didáctico:** Nos interesó el enfoque educativo del proyecto, ya que creemos que su análisis puede aportar no solo conocimientos técnicos, sino también una mejor comprensión sobre cómo aplicar principios de diseño en proyectos de propósito formativo.

### Componentes clave del proyecto:

- `game-engine/`: Núcleo del motor del juego y lógica de interacción.
- `core/`: Contiene estructuras básicas y utilidades generales.
- `gui/`: Interfaz gráfica del juego.
- `level/`: Define los niveles y retos del jugador.
- `vm/`: Componentes relacionados con la máquina virtual simulada en el juego.

Estos módulos representan diferentes responsabilidades dentro de la arquitectura y son candidatos ideales para aplicar técnicas de detección de defectos estructurales.
