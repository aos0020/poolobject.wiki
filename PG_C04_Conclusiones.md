## Conclusiones aplicaciones de identificación de defectos del grupo 1

Analizar la experiencia de identificación de defectos mediante herammientas y la necesidad de revisiones humanas por expertos para evitar falsos negativos.  

Preguntas:
¿Es objetiva la identificación de defectos mediante reglas de detección? Es decir ¿la regla de
detección puede identificar falsos positivos en las entidades de código?

¿Ayudan las métricas a localizar defectos de código?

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