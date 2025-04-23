##  Preguntas de reflexión para las conclusiones 

¿Es objetiva la identificación de defectos mediante reglas de detección? Es decir ¿la regla de
detección puede identificar falsos positivos en las entidades de código?

La identificación de defectos mediante reglas de detección no es completamente objetiva. Aunque las reglas se basan en patrones bien definidos, pueden generar falsos positivos si no se consideran aspectos contextuales del código. Por ejemplo, una clase detectada como “God Class” puede haber sido diseñada así por motivos arquitectónicos justificados. Por tanto, es necesario interpretar los resultados en el contexto del diseño del software y no asumir automáticamente que todo defecto detectado es relevante.

¿Ayudan las métricas a localizar defectos de código?

Sí, las métricas son una herramienta muy útil para identificar posibles defectos, ya que permiten observar desviaciones en la complejidad, cohesión o acoplamiento de las entidades del código. Por ejemplo, un valor elevado de WMC (Weighted Methods per Class) puede indicar una clase con demasiada lógica, lo que sugiere un posible “Long Class” o “God Class”.

¿Todos los defectos de código pueden ser localizados con métricas de código? Indica algún ejemplo
de los obtenidos después de realizar la práctica.

Respecto a la herramienta InCode ¿qué fortalezas y debilidades idénticas en su funcionalidad
relaciona con la detección de defectos de código?

Respecto a la herramienta PMD ¿qué fortalezas y debilidades idénticas en su funcionalidad relaciona
con la detección de defectos de código?


Las herramientas automáticas como PMD e InCode son muy útiles para la detección rápida de defectos estructurales y de estilo, como:  
- Duplicación de código (con InCode y CPD)  
- Complejidad excesiva (Cyclomatic / NPath)  
- Clases grandes o con demasiadas responsabilidades
Sin embargo hay que aplicar demasiados filtros, detectan "demasiados" defectos , que por ejemplo PMD los marca como verde, que realmente se pueden omitir.

Estas herramientas pueden ayudar a la legibilidad del código pero creo que sigue haciendo falta la las revisiones humanas, para revistar por ejemplo patrones de diseño mal aplicados, demasiada complejidad que no pueda detectar la herramienta.



## Conclusión de general

Analizar los datos en común 