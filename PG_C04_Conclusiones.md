## Preguntas de reflexión

### ¿Es objetiva la identificación de defectos mediante reglas de detección? Es decir, ¿la regla de detección puede identificar falsos positivos en las entidades de código?

La identificación de defectos mediante reglas de detección no es completamente objetiva. Aunque las reglas se basan en patrones bien definidos, pueden generar falsos positivos si no se consideran aspectos contextuales del código. Por ejemplo, una clase detectada como “God Class” puede haber sido diseñada así por motivos arquitectónicos justificados. Por tanto, es necesario interpretar los resultados en el contexto del diseño del software y no asumir automáticamente que todo defecto detectado es relevante.

### ¿Ayudan las métricas a localizar defectos de código?

Sí, las métricas son una herramienta muy útil para identificar posibles defectos, ya que permiten observar desviaciones en la complejidad, cohesión o acoplamiento de las entidades del código. Por ejemplo, un valor elevado de WMC (Weighted Methods per Class) puede indicar una clase con demasiada lógica, lo que sugiere un posible “Long Class” o “God Class”.

### ¿Todos los defectos de código pueden ser localizados con métricas de código? Indica algún ejemplo de los obtenidos después de realizar la práctica.

No. Algunos defectos requieren un análisis más semántico o contextual. En este enlace [ByteLegend](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CheckRunGitHubEvent.java#L844) podemos observar la clase CheckRun con el defecto 'Too Many Fields', aportado en la captura de pantalla del reporte de PMD que filtramos en Excel mas adelante.

### Respecto a la herramienta InCode, ¿qué fortalezas y debilidades idénticas en su funcionalidad relaciona con la detección de defectos de código?

**Fortalezas:**
- Gracias a su detección de defectos permite una detección más alineada con los principios de diseño OO.
- Ofrece visualizaciones claras y detalladas de cada entidad de código con defectos.

**Debilidades:**
- No tiene soporte continuo para proyectos grandes o modernos si no se actualiza manualmente.
- La usabilidad es limitada y puede requerir ajustes técnicos o instalación compleja.

Este es el resultado que hemos obtenido:

![image](https://github.com/user-attachments/assets/37107219-0410-40b3-8bc0-c0616720926d)


### Respecto a la herramienta PMD, ¿qué fortalezas y debilidades idénticas en su funcionalidad relaciona con la detección de defectos de código?

**Fortalezas:**
- Fácil de integrar como plugin en Eclipse y otras herramientas.
- Proporciona una detección rápida de errores comunes y violaciones de estilo.

**Debilidades:**
- Sus tipos de defectos es más básico y no cubre muchos de los code smells definidos por Fowler.
- Puede generar muchos falsos positivos si no se ajusta la configuración de reglas.

![image](https://github.com/user-attachments/assets/585fcd8e-08fc-4757-9462-6c767cfd8e56)


Estas herramientas pueden ayudar a la legibilidad del código pero creo que sigue haciendo falta las revisiones humanas, para revisar por ejemplo patrones de diseño mal aplicados, demasiada complejidad que no pueda detectar la herramienta.



## Conclusión

Tras analizar el repositorio ByteLegend con las herramientas InCode y PMD, y aplicar métricas orientadas a objetos, se ha comprobado que la detección de defectos de diseño es un proceso semi-automático que requiere validación humana. Las herramientas son complementarias: PMD permite un análisis superficial rápido, mientras que InCode facilita la detección de defectos más profundos y estructurales.

Sin embargo, la detección objetiva depende de la interpretación del desarrollador y del contexto de uso del proyecto. Las métricas han resultado útiles como punto de partida para localizar áreas problemáticas, pero no son suficientes por sí solas.

La combinación de herramientas, métricas y análisis manual permite una evaluación más completa del atributo de facilidad de mantenimiento del software.

InCode proporciona una interpretación global del sistema que refuerza estas observaciones. Detecta jerarquías de clases poco profundas, con predominio de clases independientes y relaciones de herencia escasas. Las clases suelen ser bastante grandes, organizadas en paquetes muy densos (muchas clases por paquete). Los métodos, aunque son relativamente cortos, contienen una lógica compleja con muchas ramificaciones condicionales. Además, muestran una alta intensidad de acoplamiento (muchas llamadas a métodos), aunque con baja dispersión (llamadas a pocos tipos de clases).

A nivel cuantitativo, se ha obtenido:

- **NOP (Número de paquetes)**: 9  
- **NOC (Número de clases)**: 295  
- **NOM (Número de métodos)**: 8543  
- **NOC/NOP** = 32,77 (promedio de clases por paquete)  
- **NOM/NOC** = 28,95 (promedio de métodos por clase)  

Estos valores refuerzan la idea de una organización densa y compleja que puede dificultar el mantenimiento si no se gestiona adecuadamente.

Además, no se ha observado ninguna clase abstracta excepto en una de las clases (`GitHubEvent`) del fichero `GitHubEvent.java`, lo que tiene un impacto directo en la métrica de abstracción (**A = NAC(NOAC en InCode) / NTC**), cuyo valor resulta ser **0** al no existir clases abstractas significativas (**NAC = 0**). Esto refleja un **sistema con un nivel de abstracción mínimo y una estabilidad también mínima**, lo cual es preocupante en términos de extensibilidad y mantenibilidad a largo plazo.

Esta falta de abstracción se ve reflejada en patrones de diseño poco aprovechados, y se manifiesta en la repetición de código en múltiples clases como `Repo`, `Repo2`, `Repository` y `Repository2`, que replican funcionalidad de forma innecesaria y generan un elevado número de líneas duplicadas. Este problema, ya identificado en los defectos de código detectados anteriormente, puede derivar en un mayor esfuerzo de mantenimiento, mayor probabilidad de errores y una evolución más costosa del sistema a futuro.

Por tanto, aunque las herramientas automáticas aportan valor inicial, este análisis confirma que **la revisión humana y la aplicación de buenas prácticas de diseño siguen siendo imprescindibles** para asegurar un desarrollo sostenible y de calidad.
