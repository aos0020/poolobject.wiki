## Conclusiones intervalos de medidas y valores anómalos del grupo 1

ID-SmartTracker  
Tamaño: 11,517 líneas de código (LOC)  
Estado general: Estable  
Observaciones:  
•	- Buen punto de partida.  
•	- Su estructura sencilla y métricas contenidas indican que está bien modularizado y puede escalar sin problemas mayores.  
•	- ⚠️ A vigilar: El acoplamiento inverso (CBOI) podría indicar una clase de la que dependen muchas otras.  
facerecognizeapp   
Tamaño: 41,273 líneas de código (LOC)  
Estado general: Irregular  
Observaciones:  
•	- Mezcla clases simples con otras muy complejas.  
•	- Alto acoplamiento (CBO) y baja cohesión (LCOM5) en algunas clases.  
•	- ⚠️ Recomendación: Reestructurar clases con WMC, RFC y TLOC altos. Posiblemente existan clases 'Dios' que concentran demasiada lógica.  
AndroidCamera  
Tamaño: 165,025 líneas de código (LOC)  
Estado general: Balanceado  
Observaciones:  
•	- Buen trabajo de modularización, incluso en un sistema grande.  
•	- Las clases complejas están dentro de lo razonable.  
•	- ⚠️ Recomendación: Revisar periódicamente las clases más pesadas según WMC y TLOC.  
Emotion-recognition  
Tamaño: 101,326 líneas de código (LOC)  
Estado general: Controlado 
Observaciones:  
•	- Algunas clases tienen complejidad elevada (WMC, RFC, TLOC).  
•	- En general sigue una buena separación de responsabilidades.  
•	- ⚠️ Recomendación: Auditar las clases con más carga lógica y verificar si cumplen el principio de responsabilidad única.  
Resumen General  
Proyecto	LOC	Estado General	Observaciones Clave  
ID-SmartTracker	11,517	Estable	Modular, ideal para crecer.  
facerecognizeapp	41,273	Irregular	Mezcla simplicidad y complejidad excesiva.  
AndroidCamera	165,025	Balanceado	Buen diseño para un sistema grande.  
Emotion-recognition	101,326	Controlado	Picos de complejidad en algunas clases.  




## Conclusiones intervalos de medidas y valores anómalos del grupo 2
Analizar los valores de las medidas (umbrales y anómalos)  desglosando por autor/tipo de entidad y por tipo de característica de la entidad de código (tamaño complejidad, herencia...) 


## Conclusiones intervalos de medidas y valores anómalos del grupo 3




## Conclusiones intervalos de medidas y valores anómalos del grupo 4




## Conclusión de general convergencia

Analizar los datos en común 