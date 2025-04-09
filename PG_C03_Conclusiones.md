## Conclusiones intervalos de medidas y valores anómalos del grupo 1
####  Proyecto 1 – ID-SmartTracker  
Diseño: Muy estable y uniforme entre Q1 y Q3.  
* CBO: Constante (1), dentro del rango medio.  
* CBOI: Cero → no hay acoplamiento inverso.
* Otras métricas (LCOM5, NLM, RFC, WMC): Todas constantes y bajas.  

Conclusión: Diseño sencillo y modular. No hay señales de complejidad ni acoplamiento preocupantes.  
Ideal como proyecto base o para escalar.

####  Proyecto 2 – facerecognizeapp  
* Q1: Muy simple y limpia.  
* Q3: Clases con:  
* CBO = 2 → acoplamiento elevado.  
* LCOM5 = 2 → baja cohesión.  
* NLM = 5.25, NM = 8, RFC = 8, WMC = 10 → complejidad significativa.  

Conclusión: Contraste fuerte entre clases simples y complejas.  
Refactorización recomendada en clases con LCOM5, NLM y WMC altos.  

#### Proyecto 3 – AndroidCamera  
* Q1: Muy simple (todo en 1 o 0).  
* Q3:  
* CBO = 2, NLM = 3, NM = 4, RFC = 4.25, WMC = 7.25.  
* Complejidad moderada en clases avanzadas.  

Conclusión: Balanceado, algunas clases con más lógica, pero nada fuera de control.  

#### Proyecto 4 – Emotion-recognition  
* Q1: Simplicidad total. 
* Q3: 
* LCOM5 = 2 → pérdida de cohesión.  
* NLM = 2, NM = 2.5, RFC = 2.56, WMC = 4 → complejidad controlada pero presente.  

Conclusión: Generalmente simple, pero algunas clases necesitan revisión. Cohesión baja.  

**Conclusión General**  
**ID-SmartTracker**, proyecto Estable, sin complejidad ni acoplamiento; ideal para crecer.  
**facerecognizeapp**,proyecto Irregular, contraste fuerte entre clases simples y muy complejas.  
**AndroidCamera**,proyecto Balanceado, buen diseño modular, controlado a pesar del tamaño.  
**Emotion-recognition**,proyecto Controlado, algunas clases muestran pérdida de cohesión.  


**Valores Anómalos**  
En dos casos (ambos en el cuartil Q3 de los proyectos 2 y 4), la métrica LCOM5 supera el umbral aceptable de 1, lo que indica una baja cohesión.  

Esto sugiere que esas clases tienen métodos que no comparten suficientes atributos, lo cual puede ser síntoma de responsabilidades mal definidas.  

## Conclusiones intervalos de medidas y valores anómalos del grupo 2
Analizar los valores de las medidas (umbrales y anómalos)  desglosando por autor/tipo de entidad y por tipo de característica de la entidad de código (tamaño complejidad, herencia...) 


## Conclusiones intervalos de medidas y valores anómalos del grupo 3




## Conclusiones intervalos de medidas y valores anómalos del grupo 4




## Conclusión de general convergencia

Analizar los datos en común 