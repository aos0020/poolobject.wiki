En este apartado se presentan un conjunto de entidades de código con defectos identificadas. 
Para la identificación de defectos se utilizan herramientas específicas (InCode y PMD), herramientas de medición y valores umbrales (SourceMeter y RefactorIT) e inspecciones de código manual.

Por cada instancia del defecto identificada se debe crear una fila con la siguiente información:
C1: Nombre del defecto.
C2: Tipo de la entidad [subsistema|clase|método].
C3: Nombre único (cualificado) de la entidad anómala. Un mismo defecto puede involucrar varias entidades, una fila por cada una. 
C4: Rango de líneas de código donde aparece e hiperenlace al código fuente de la entidad del repositorio público  
C5: Conjunto de métricas e intervalos utilizados para su identificación si existen.
C6: Otras consultas aplicadas para la detección.

### Paquetes con defectos
|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
                         
### Clases con defectos


**Defectos dentro de clases- Medibles**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| ExcessiveParameterList           |    Método       |  CheckRunGitHubEvent.java  |   [581-595](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CheckRunGitHubEvent.java)              | NP        |   PDM                                   | 
|TooManyFields            |    Método       | CheckRunGitHubEvent.java        |  [4004-4763](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CheckRunGitHubEvent.java)         |    NOA                           |PDM                                    |
| CyclomaticComplexity           |           | CheckRunGitHubEvent.java       | [418-480](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CheckRunGitHubEvent.java)       |     VG                           | PDM                                   |
|  LongVariable          |  Variable         | heckRunGitHubEvent.java        |  [369](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CheckRunGitHubEvent.java)            |                         |PDM                                    |
| NPathComplexity           |   Método        |  CheckRunGitHubEvent.java   |[482-498](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CheckRunGitHubEvent.java)   |    NPath                            | PDM                                   |
|  ExcessiveParameterList                     |    Método              |  CheckRunGitHubEvent.java           | [907-926](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CheckRunGitHubEvent.java)           |   NP                      | PDM                                   |

**Defectos dentro de clases- Complejidad innecesaria**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |



**Defectos dentro de clases -  Duplicación**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|    Internal Duplication        |  Metodo         |CreatePullRequestResponse.java  |  [7677](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/response/CreatePullRequestResponse.java)        |      | Incode                                      |
|    Internal Duplication        | Metodo                   |WorkflowRunGitHubEvent.java  | [4957](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/WorkflowRunGitHubEvent.java)         |      | Incode                                      |
|    Internal Duplication        | Metodo                   |WorkflowRunGitHubEvent.java  |  [817](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/WorkflowRunGitHubEvent.java)        |      | Incode                                      |
|    Internal Duplication        | Metodo                   | PullRequestGitHubEvent.java |[8368](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/PullRequestGitHubEvent.java)          |      | Incode                                      |
|    Internal Duplication        |  Metodo                  |PullRequestGitHubEvent.java  | [6673](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/PullRequestGitHubEvent.java)         |      | Incode                                      |
|            |           |             |          |                         |                    |

**Defectos dentro de clases -  Lógica condicional**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|    SimplifyBooleanExpressions        |           |CommitStatusGitHubEvent.java     |[337](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CommitStatusGitHubEvent.java)          |                         | PDM                                   |
| SimplifyBooleanExpressions                    |           | CommitStatusGitHubEvent.java            | [1025](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CommitStatusGitHubEvent.java)          |                         | PDM                                   |
| SimplifyBooleanExpressions                   |           |  CommitStatusGitHubEvent.java          |  [1275](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CommitStatusGitHubEvent.java)          |                         |  PDM                                  |
| SimplifyBooleanExpressions                   |           | CommitStatusGitHubEvent.java            | [1595](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CommitStatusGitHubEvent.java)          |                         |    PDM                |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases - Datos**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|  Data Clumps          |     Método      |            | [1675](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/response/GetPullRequestResponse.java)           |                         | InCode| 
|  Data Clumps          |     Método      |             | [5051](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/response/GetPullRequestResponse.java)          |                         |  InCode                  |
|  Data Clumps          |     Método      |              | [433](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/release/GetReleaseAssetResponse.java)         |                         | InCode                   |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases – Herencia**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|   LawOfDemeter         |           |             | [204](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CommitStatusGitHubEvent.java)          |                         | PDM                    |
|   LawOfDemeter         |           |             | [1214](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CommitStatusGitHubEvent.java)           |                         | PDM                    |
|   LawOfDemeter         |           |             | [1654](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CommitStatusGitHubEvent.java)          |                         |  PDM                   |
| Sibling Duplication           |           |             | [125](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/WorkflowJobGitHubEvent.java)          |                         |    InCode                |
| Sibling Duplication           |           |              | [1654](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/PullRequestGitHubEvent.java)         |                         |      Incode              |
|            |           |             |          |                         |                    |


**Defectos entre clases – Responsabilidad**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|  CouplingBetweenObjects          |           |   [2](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/PullRequestGitHubEvent.java)            |          |  PDM                        |                    |
|  NPathComplexity          |           |   [140](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/PullRequestGitHubEvent.java)            |   Npath       |   PDM                       |                    |
|  CyclomaticComplexity|           |   [554](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/StarGitHubEvent.java)            |   VG       |   PDM                       |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases- Adecuación al cambio**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|  CouplingBetweenObjects          |           |   [2](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CreatePullRequestResponse.java)            |          |   CBO|                    |PDM                       
|   LawOfDemeter         |           |  [1414](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/PullRequestGitHubEvent.java)            |          |    | PDM                                          |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|  |           |             |          |                         |                    |


**Defectos entre clases- Biblioteca de clases**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |



### Métodos con defectos

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
