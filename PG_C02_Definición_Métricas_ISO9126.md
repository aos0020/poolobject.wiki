
| Nombre medida 1      | Lenguaje de programación sobre los que trabajan	  |
|----------------------|--------------------------|
| Propósito            | Cúal es el número de lenguajes soportados por la herramienta   |
| Método de aplicación | Conocer el número de lenguajes soportados por la herramienta                         |
| Medición fórmula     | NumLen = Numero de Lenguajes Len = Lenguaje                     |
| Interpretación       | 0 <= NL (Cuanto más alto NL mejor)                         |
| Tipo escala          | Absoluta                         |
| Tipo medida          | NL = Count Len                         |
| Fuente de medición   | Revisión Documentación Herramienta                         |



| Nombre medida 2      | Integración con repositorios de gestión de proyectos (Github, Bitbucket, GitLab)|
|----------------------|--------------------------|
| Propósito            |   Cuál es el número de repositorios de gestión soportados por la herramienta                       |
| Método de aplicación |   Conocer el número de repositorios de gestión soportados por la herramienta                       |
| Medición fórmula     |   NumRep    = Número de Repositorios Rep = Repositorios                    |
| Interpretación       |   0 <= NumRep ( Cuanto más alto NumRep mejor)                       |
| Tipo escala          |   Absoluta                       |
| Tipo medida          |   NumRep = Count  Rep                     |
| Fuente de medición   |   Revisión Documentación Herramienta                         |


| Nombre medida 3      | Herramienta independiente o sólo accesible desde servicio on cloud|
|----------------------|--------------------------|
| Propósito            |   Identificar el tipo de acceso que ofrece la herramienta                       |
| Método de aplicación |   Verificar si la herramienta es de escritorio, cloud o ambas                      |
| Medición fórmula     |   Desktop, Cloud o Ambos                      |
| Interpretación       |   Es favorable si la herramienta admite ambas opciones                       |
| Tipo escala          |   Nominal                      |
| Tipo medida          |   Desktop, Cloud, ambas                     |
| Fuente de medición   |   Revisión Documentación Herramienta                       |


| Nombre medida 4      | Número de métricas de código que calcula|
|----------------------|--------------------------|
| Propósito            | Medir cuantas métricas de calidad de código son evaluadas por la herramienta                       |
| Método de aplicación | Contar el número de métricas evaluadas por la herramienta.                          |
| Medición fórmula     | X = A , A = Número total de métricas de código evaluadas.                         |
| Interpretación       | 0 <= X Cuanto mas grande mejor.                         |
| Tipo escala          | Absoluta                         |
| Tipo medida          | Count                         |
| Fuente de medición   | Documentación de la Herramienta                         |


| Nombre medida 5      |Número de características ISO/IEC 25000 						  |
|----------------------|--------------------------|
| Propósito            | Medir cuántas de las características de calidad definidas en la norma ISO/IEC 25010 están soportadas por la herramienta                         |
| Método de aplicación | Identificar cuántas de las 8 características de calidad del producto de la ISO/IEC 25010 (Adecuación Funcional, Rendimiento, Compatibilidad, Usabilidad, Fiabilidad, Seguridad, Mantenibilidad y Portabilidad)  son soportadas                         |
| Medición fórmula     | X = A/8 , donde A es el número de características cubiertas, y 8 el total                         |
| Interpretación       | X <= 1 , un valor mas cercano a 1 tendrá una cobertura mas completa                         |
| Tipo escala          | Absoluta                         |
| Tipo medida          | Tanto por ciento. (count/count)                         |
| Fuente de medición   | Documentación                         |


| Nombre medida 6      | Configuración de reglas/issue/heurísticas de calidad						  |
|----------------------|--------------------------|
| Propósito            |Definir y aplicar reglas de análisis estático para identificar problemas de calidad en el código                          |
| Método de aplicación | Configuración de un conjunto de reglas en herramientas de análisis de código                         |
| Medición fórmula     | X = Verdadero o Falso                          |
| Interpretación       | X = Verdadero, permite configurar, X=Falso, no permite configurar                         |
| Tipo escala          | Verdadero o Falso                         |
| Tipo medida          | Nominal                         |
| Fuente de medición   | Documentación herramienta.                        |

| Nombre medida 7     | Exportación de resultados (cvs/html/xml)|
|----------------------|--------------------------|
| Propósito            |  El propósito es evaluar cómo la deuda técnica afecta el mantenimiento y la evolución del software.                        |
| Método de aplicación |  Se utiliza el análisis de código para identificar "olores de código" y seguir prácticas de desarrollo que puedan generar deuda técnica.                        |
| Medición fórmula     |  Una posible fórmula es calcular el número de líneas de código afectadas por la deuda técnica dividido por el total de líneas de código. Esto da una idea del porcentaje del código que requiere revisión.                        |
| Interpretación       |  Un valor más alto indica un mayor impacto negativo de la deuda técnica en el proyecto, lo que puede retrasar futuras actualizaciones o mejoras.                        |
| Tipo escala          |  La escala es absoluta, ya que se mide en términos de cantidad de código afectado.                      |
| Tipo medida          |  El tipo de medida es "Count", ya que se cuenta el número de líneas de código involucradas.                       |
| Fuente de medición   |  Las herramientas de análisis de código y seguimiento de proyectos son las fuentes principales para medir la deuda técnica.                        |

| Nombre medida 8     | Número de indicadores gráficos con los que trabaja|
|----------------------|--------------------------|
| Propósito            |  Evaluar el impacto de la deuda técnica en el mantenimiento y evolución del software.                        |
| Método de aplicación |  Análisis de código, identificación de "olores de código", y seguimiento de prácticas de desarrollo.                        |
| Medición fórmula     |  Número de indicadores de deuda técnica identificados / Total de líneas de código.                        |
| Interpretación       |  Cuanto mayor sea el valor, mayor será el impacto negativo de la deuda técnica en el proyecto.                        |
| Tipo escala          |       Absoluta                   |
| Tipo medida          |       Count                   |
| Fuente de medición   |  Herramientas de análisis de código y seguimiento de proyectos.                        |

| Nombre medida 9     | ¿Análiza la deuda técnica?|
|----------------------|--------------------------|
| Propósito            | Evaluar y cuantificar el impacto de la deuda técnica en la mantenibilidad y calidad del software.                          |
| Método de aplicación | Uso de métricas específicas como complejidad ciclomática, duplicación de código, o análisis estructural mediante herramientas automatizadas.                         |
| Medición fórmula     | Depende del enfoque: puede ser el cálculo del costo de reparación (e.g., puntos de función COSMIC, SQALE Model) o clasificación por severidad de problemas estructurales.                         |
| Interpretación       | Valores altos indican mayor deuda técnica, lo que implica mayor esfuerzo y costo para su resolución.                         |
| Tipo escala          | Nominal                     |
| Tipo medida          | Verdadero /Falso                        |
| Fuente de medición   | Herramientas de análisis estático del código, revisiones manuales o métricas estándares como puntos de función COSMIC,SQALE Model.                         |

| Nombre medida 10     | ¿Gestiona las revisiones manuales y falsos positivos detectados por la aplicación?|
|----------------------|--------------------------|
| Propósito            |  Evaluar la capacidad del software para gestionar revisiones manuales y minimizar los falsos positivos, asegurando la precisión y eficiencia en los procesos de revisión.                        |
| Método de aplicación |  Uso de herramientas automatizadas para identificar falsos positivos y realizar un seguimiento de las revisiones manuales, complementado con auditorías y pruebas para verificar su efectividad.                        |
| Medición fórmula     |  Número de falsos positivos detectados / Total de alertas generadas. Adicionalmente, porcentaje de revisiones manuales gestionadas correctamente.                        |
| Interpretación       |  Un menor porcentaje de falsos positivos indica mayor precisión del sistema. Una alta proporción de revisiones manuales correctamente gestionadas refleja un control efectivo del proceso.                        |
| Tipo escala          |  Nominal                        |
| Tipo medida          |  Verdadero /Falso                        |
| Fuente de medición   |  Herramientas de análisis estático del código, sistemas de gestión de revisiones, y auditorías manuales.                        |

| Nombre medida 11     | ¿Qué tipo de licencia tiene la aplicación?|
|----------------------|--------------------------|
| Propósito            |  Identificar de que tipo de licencia es la aplicación                        |
| Método de aplicación |  Verificar si la licencia es de tipo gratuita, limitada o de pago                        |
| Medición fórmula     |  Gratuita, Limita, Pago                        |
| Interpretación       |  Es favorable si la licencia es de pago, tiene más herramientas                        |
| Tipo escala          |  Nominal                      |
| Tipo medida          |  Gratis / Limitada / PAGO                      |
| Fuente de medición   |  Documentación de la Herramienta                            |