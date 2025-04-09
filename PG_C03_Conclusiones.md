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

**1. MÉTRICAS DE CLASE (ENTIDADES DE CLASE)**

A. ACOPLAMIENTO
  - CBO (Coupling Between Objects): 0.9375 - 5.75
  * Umbral aceptable < 5. Valores > 5 indican alto acoplamiento. Anómalo > 5.75- CBOI (Coupling Between Objects Inverso): 0 - 0
  * Las clases no son utilizadas por otras. Puede deberse a clases internas o no utilizadas.

B. HERENCIA
  - DIT (Depth of Inheritance Tree): 0 - 0.25
  * Prácticamente sin herencia. Profundidad muy baja.- NOC (Number of Children): 0 - 0
  * Ninguna subclase detectada. Diseño basado en composición.

C. COHESIÓN
  - LCOM5 (Lack of Cohesion in Methods): 1 - 2
  * Valores cercanos a 0 indican alta cohesión. Valores > 2 serían negativos. Rango aceptable.

D. TAMAÑO Y VISIBILIDAD
  - NA / NLA / NPA / NLPA (Nº de atributos totales, locales, públicos): 0 - 0
  * No se detectan atributos públicos. Buen encapsulamiento.
  - NM (Número de métodos): 1.75 - 15.125
  * Tamaño moderado. Anómalos si > 20.
  - NLM (Métodos locales): 1.75 - 9
  - NPM / NLPM (Métodos públicos): 1.75 - 12 / 1 - 6.75
  * Rango razonable para diseño orientado a objetos.

E. COMPLEJIDAD
  - RFC (Response for Class): 2 - 18.75
  * Indica cuántos métodos puede ejecutar una clase. Rango moderado. Anómalo si > 20.
  - WMC (Weighted Methods per Class): 2.625 - 15.25
  * Medida de complejidad total. Aceptable si < 20. Anómalo > 20.

**2. MÉTRICAS DE MÉTODO (ENTIDADES DE MÉTODO)**

  - McCC (Complejidad ciclomática de McCabe): 0 - 1
  * Muy baja complejidad. Ideal < 10. Ningún valor anómalo.

**3. MÉTRICAS DE COMPONENTE (TAMAÑO GLOBAL)**

  - TLOC (Total Lines of Code): 13,517.5 - 132,352.5
  * Tres proyectos bajo 50k LOC. Uno supera 100k (mekhq). Anómalo si > 100,000 líneas.

**ANÁLISIS POR CARACTERÍSTICA DE ENTIDAD**
  - Tamaño: Moderado en métodos y clases.ç
  - Proyecto mekhq es notablemente más grande.
  - Complejidad: Baja en métodos, moderada en clases. Ninguna clase individualmente preocupante.
  - Herencia: Inexistente. Diseño basado en composición.
  - Acoplamiento: CBO alto en algunas clases (>5.75). Potencial fragilidad.
  - Cohesión: Adecuada (LCOM5 entre 1 y 2).
  - Visibilidad: Alta encapsulación. No hay atributos públicos.

**VALORES ANÓMALOS DETECTADOS**
 1. CBO > 5.75 -> Clases muy acopladas. Aumentan dependencia entre componentes.
 2. RFC > 18.75 -> Clases con muchas respuestas posibles. Difíciles de testear.
 3. WMC > 15.25 -> Clases con elevada carga de responsabilidad.
 4. TLOC > 100,000 -> Código muy extenso. Potencialmente difícil de mantener.

**CONCLUSIONES FINALES**
 Los proyectos analizados se encuentran en rangos aceptables de calidad estructural. La encapsulación es muy buena,
 y la complejidad se mantiene controlada en su mayoría. Se detectan algunos valores fuera de umbrales recomendables
 en acoplamiento y tamaño total del código en el caso de mekhq. La herencia apenas se utiliza, lo que puede indicar una
 preferencia por composición. No se han detectado métodos excesivamente complejos.


## Conclusiones intervalos de medidas y valores anómalos del grupo 3
# Mantenibilidad general
Los proyectos muestran valores bajos en CBO 0-2 (acoplamiento entre objetos) excepto (Q3) enotes (4) y DIT (profundidad de herencia) 0-1, lo que sugiere diseños modulares y jerarquías de clase simples. Sin embargo, algunos proyectos (como Password-and-Notes-Manager) presentan TLOC algo elevados (7828 líneas) aunque no es un proyecto grande, que indican posibles riesgos de mantenibilidad si no se modularizan adecuadamente. Tambien enotes presenta cierto acoplamiento.
# Cohesión y complejidad
Los valores LCOM5 (falta de cohesión) cercanos a 0 o 1 en la mayoría de casos reflejan métodos bien agrupados por responsabilidades. Los McCC (complejidad ciclomática) bajos (1-2) confirman una lógica de código simple y testeable.
# Riesgos destacados
1. enotes (Q3) muestra CBO=4 y RFC=7, señalando un mayor acoplamiento entre clases y métodos más propensos a errores.
2. Notes-Manager (Q3) tiene NLM=5 y NLPM=5, sugiriendo una posible sobrecarga de métodos por clase.
3. Complejidad ciclomática: Valores bajos de McCC (1-2) son positivos, pero el incremento en WMC (ej: 9 en enotes) alerta sobre métodos sobredimensionados, tambien podría dificultar pruebas unitarias.

# Resumiendo:
Los proyectos analizados cumplen con estándares básicos de calidad, pero requieren atencion en:
- Modularización de código en proyectos algo mas grandes 'Password-and-Notes-Manager'
- Control de acoplamiento en 'enotes'
- Gestión de complejidad en '4geeksNotesManager'.
  
Tabla resumen:

| **Proyecto**              | **Riesgo principal**                     | **Impacto**                                  |
|---------------------------|------------------------------------------|---------------------------------------------|
| 'enotes'                  | Alto **RFC** (7 en Q3) y **WMC** (9)    | Mayor probabilidad de errores en ejecución  |
|'Notes-Manager'          | **NLM=5** y **NLPM=5** en Q3            | Sobrecarga de métodos por clase             |
|'4geeksNotesManager'     | **McCC=2** en Q3                        | Complejidad ciclomática creciente           |
|'Password-and-Notes-Manager' | **TLOC=7828** (sin modularización)    | Dificultad para escalar y depurar           |



## Conclusiones intervalos de medidas y valores anómalos del grupo 4
* **1. Métricas de clase**

**Acoplamiento**
El valor de CBO oscila entre 0.1875 y 4.0625, lo cual indica un acoplamiento entre clases relativamente bajo. Este dato es positivo, ya que se mantiene por debajo del umbral crítico de 5, señalando un diseño modular y sin dependencias excesivas. En cuanto a CBOI, se mantiene en 0, lo que sugiere que estas clases no son utilizadas por otras. Esto puede deberse a que se trata de componentes internos o con un bajo grado de reutilización en el sistema.

**Herencia**
Los valores tanto de DIT como de NOC son cero en todos los casos. Esto revela la ausencia de herencia en el diseño, lo que indica que se ha optado por un modelo basado exclusivamente en la composición. No se observa estructura jerárquica entre las clases.

**Cohesión**
Los valores de LCOM5 se sitúan entre 1 y 2. Este intervalo es indicativo de una cohesión adecuada dentro de las clases. Se puede interpretar que los métodos comparten atributos comunes y que la lógica interna está correctamente unificada, lo cual es deseable para mantener la claridad y la mantenibilidad.

**Tamaño y visibilidad**
Respecto a los atributos (NA, NLA, NPA, NLPA), todos presentan valor 0, lo cual implica que las clases no tienen atributos públicos, reforzando un uso apropiado del principio de encapsulamiento.
En cuanto a los métodos, se registran entre 2 y 8.43 por clase, lo que representa un tamaño controlado y coherente. Tanto los métodos locales como los públicos (NLM, NPM, NLPM) siguen esta misma tónica, sin sobresalir por exceso. No hay señales de clases demasiado grandes o con una carga funcional excesiva.

**Complejidad**
Los valores de RFC están entre 2 y 16.375, lo cual indica que la cantidad de métodos que pueden ser ejecutados en respuesta a un mensaje es razonable.
Del mismo modo, WMC se mantiene en un rango bajo (2.18 a 10), lo cual implica que la complejidad total de las clases está bajo control. Ninguna clase parece sobresalir por contener demasiada lógica interna.

* **2. Métricas de método**

La complejidad ciclomática McCC va de 1 a 2. Estos valores se encuentran muy por debajo del umbral preocupante (10), lo que sugiere que los métodos son sencillos y directos. La legibilidad y la facilidad para realizar pruebas se ven favorecidas por esta simplicidad.

* **3. Métricas del sistema**

El proyecto tiene un tamaño reducido, con líneas de código totales (TLOC) que oscilan entre 487.5 y 1615.5. Esto sitúa al sistema en una escala muy contenida, sobre todo si se compara con otros proyectos que superan las 50,000 líneas. Esta dimensión facilita el mantenimiento y la revisión del código.

* **Conclusión**

Los resultados obtenidos revelan un proyecto compacto y bien estructurado. Las clases están cohesionadas, poco acopladas y con una complejidad interna baja. No se emplea herencia, lo que puede estar alineado con un diseño basado en componentes y composición.
Además, la ausencia de atributos públicos y la distribución equilibrada de métodos indican un diseño orientado a objetos bien aplicado. No se detectan valores que puedan considerarse anómalos o preocupantes. En resumen, el proyecto muestra un perfil estructural sólido y fácil de mantener.


## Conclusión de general convergencia

Analizar los datos en común 