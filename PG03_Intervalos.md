En este apartado se presentan un resumen de los intervalos propuestos por los estudiantes y calculados a partir de los estadísticos percentil 25% y percentil 75% de los valores de sus mediciones. 
En este [vídeo](https://youtu.be/ZDrXkTPZ4-s) te enseña el procedimiento de medición con SourceMeter y este otro [vídeo](https://youtu.be/8Sxzlf5Z5ng) te enseña a calcular los valores umbrales de medidas utilizando el cuartil primero y tercero.

### Métricas de clases
CBO	Coupling Between Objects	Grado de acoplamiento con otras clases.  
CBOI	Coupling Between Objects (Inv.)	Acoplamiento inverso (otras clases que dependen de esta).  
DIT	Depth of Inheritance Tree	Profundidad en la jerarquía de herencia.  
LCOM5	Lack of Cohesion in Methods	Falta de cohesión entre métodos (valores altos son negativos).  
NA	Number of Attributes	Total de atributos.  
NLA	Number of Local Attributes	Atributos definidos en la clase.  
NLM	Number of Local Methods	Métodos definidos solo dentro de la clase (no heredados).  

| Nombre apellidos |   CBO|   CBOI|   DIT|   LCOM5|   NA|    NLA|  NLM|
|------------------|---------|---------|---------|---------|---------|---------|----------|
| Ángel Ortiz de Lejarazu Sánchez                 |0.75-1.25 | 0-0     |  0-0 |   1-1,25   | 0-0  |  0-0     |   1-2.25       |
| Mario Marcilla Moreno                 |  0.9375-5,75       |  0-0       |   0-0.25      |   1-2      |   0-0      |    0-0     |  1.75-9        |
| Jose Carlos Chico Mena                 |  0-1.25       |  0-0       |   0-0      |  0.75-1       |  0-0       |  0-0       |  1-3.25        |
|  Santiago Peris Bartual                | 0.1875-4.0625        | 0-0        |0-0         |   1-2      |    0-0     |    0-0     |    2-8.1875      |

NLPA	Local Public Attributes	Atributos locales que son públicos.  
NLPM	Local Public Methods	Métodos públicos definidos en la clase.  
NM	Number of Methods	Número total de métodos definidos.  
NOC	Number of Children	Cuántas subclases heredan de una clase.  
NPA	Number of Public Attributes	Atributos públicos (en general no recomendados).  
NPM	Number of Public Methods	Número de métodos públicos.  
RFC	Response for Class	Potencial número de métodos invocables por objetos de esa clase.  
WMC	Weighted Methods per Class	Suma de complejidades de métodos; mide complejidad de la clase.  


| Nombre apellidos |   NLPA|   NLPM|   NM|   NOC|   NPA|    NPM|  RFC|  WMC|
|------------------|---------|---------|---------|---------|---------|---------|----------|----------|
|Ángel Ortiz de Lejarazu Sánchez                  |  0-0    |     1-2 | 1-2.5 |  0-0 | 0-0     | 1-2.75     |  1.75-2.5     | 1-4.8         |
| Mario Marcilla Moreno                 |  0-0       |  1-6.75       | 1.75-15.125        | 0-0        |  0-0       |  1.75-12       |  2-18.75        | 2.625-15.25         |
|Jose Carlos Chico Mena                  | 0-0        |   1-2.5      |   1-3.5      | 0-0        |  0-0       | 1-2.75        | 1-4.75         | 1-4.25         |
| Santiago Peris Bartual                 |  0-0       | 1.625-5.5        |  2-8.43       | 0-0        |    0-0     |   1.625-5.125      |    2-16.375      |   2.18-10       |

### Métricas de métodos
Método	McCC	McCabe’s Cyclomatic Complexity	Número de caminos independientes en el método.


| Nombre apellidos |   McCC   | 
|------------------|----------|
| Ángel Ortiz de Lejarazu Sánchez                 |  1-3        |
| Mario Marcilla Moreno                 |  0-1        |
| Jose Carlos Chico Mena                 |  1-2        |
| Santiago Peris Bartual                 |   1-2       |

### Métricas de Componente

| Nombre apellidos |   TLOC  |
|------------------|----------|
| Ángel Ortiz de Lejarazu Sánchez                 | 5423.25-18407,5         |
| Mario Marcilla Moreno                 |  13517.5-132352.5        |
| Jose Carlos Chico Mena                 |  1509.5-4117        |
| Santiago Peris Bartual                 | 487.5 - 1615.5         |


*Foro : Sugiero que para estimar la característica de tamaño utilicemos TLOC (Total Lines of Code) en lugar de TLLOC (Total Logical Lines of Code) 

