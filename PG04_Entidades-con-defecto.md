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

| C1  | C2  | C3  | C4  | C5  | C6  |
| --- | --- | --- | --- | --- | --- |
| Many classes | Package | com.bytelegend.app.jsonmodel.generated.response|[1-1654](https://github.com/ByteLegend/ByteLegend/blob/b1e831a83b4d3d43182014e2bf8064973d1ccf00/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/release/CreateReleaseResponse.java)| NOCP,NOC/NOP,NOM/NOC | Incode |
| Many classes | Package | com.bytelegend.app.jsonmodel.generated.event | [1-6334](https://github.com/ByteLegend/ByteLegend/blob/b1e831a83b4d3d43182014e2bf8064973d1ccf00/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CheckRunGitHubEvent.java)| NOCP,NOC/NOP,NOM/NOC | Incode |
| Many classes | Package | com.bytelegend.app.jsonmodel.generated.query |[1-1012](https://github.com/ByteLegend/ByteLegend/blob/b1e831a83b4d3d43182014e2bf8064973d1ccf00/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/query/ApiGithubComUser.java)| NOCP,NOC/NOP,NOM/NOC | Incode |
| Many classes | Package | com.bytelegend.app.jsonmodel.generated.release |[1-1654](https://github.com/ByteLegend/ByteLegend/blob/b1e831a83b4d3d43182014e2bf8064973d1ccf00/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/release/CreateReleaseResponse.java)| NOCP,NOC/NOP,NOM/NOC | Incode |
| Many classes(Alert) | Package | com.bytelegend.github.utils.generated |[1-604](https://github.com/ByteLegend/ByteLegend/blob/b1e831a83b4d3d43182014e2bf8064973d1ccf00/utils/src/main/java/com/bytelegend/github/utils/generated/TiledTileset.java)| NOCP,NOC/NOP,NOM/NOC | Incode |

NOCP = Numero de clases en el paquete <br>
NOP(metrica Incode)=Numero de paquetes en el proyecto = 9  <br>
NOC(metrica Incode)=Numero de clases totales en el proyecto =  295 <br>
NOM(metrica Incode)=Numero total de metodos en el proyecto = 8543<br>
NOC/NOP = 32,77 <br>
NOM/NOC = 28,95 <br>
                         
### Clases con defectos


**Defectos dentro de clases- Medibles**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| ExcessiveParameterList           |    Método       |  CheckRunGitHubEvent.java  |   [581-595](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CheckRunGitHubEvent.java)              | NP        |   PMD                                   | 
|TooManyFields            |    Método       | CheckRunGitHubEvent.java        |  [4004-4763](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CheckRunGitHubEvent.java)         |    NOA                           |PMD                                    |
| CyclomaticComplexity           |           | CheckRunGitHubEvent.java       | [418-480](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CheckRunGitHubEvent.java)       |     VG                           | PMD                                   |
|  LongVariable          |  Variable         | heckRunGitHubEvent.java        |  [369](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CheckRunGitHubEvent.java)            |                         |PMD                                    |
| NPathComplexity           |   Método        |  CheckRunGitHubEvent.java   |[482-498](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CheckRunGitHubEvent.java)   |    NPath                            | PMD                                   |
|  ExcessiveParameterList                     |    Método              |  CheckRunGitHubEvent.java           | [907-926](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CheckRunGitHubEvent.java)           |   NP                      | PMD                                   |

**Defectos dentro de clases- Complejidad innecesaria**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|CyclomaticComplexity|Class|CheckRunGitHubEvent.java     |[4451-5925](https://github.com/ByteLegend/ByteLegend/blob/b1e831a83b4d3d43182014e2bf8064973d1ccf00/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CheckRunGitHubEvent.java#L4451)           |CYCLO|PMD|
|CyclomaticComplexity|Class|Repository(CommitStatusGitHubEvent.java) |[2671-4145](https://github.com/ByteLegend/ByteLegend/blob/b1e831a83b4d3d43182014e2bf8064973d1ccf00/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CommitStatusGitHubEvent.java#L2671)       |CYCLO|PMD|
|CyclomaticComplexity|Class|PullRequest(PullRequestGitHubEvent.java) |[3726-4789](https://github.com/ByteLegend/ByteLegend/blob/b1e831a83b4d3d43182014e2bf8064973d1ccf00/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/PullRequestGitHubEvent.java#L3726)        |CYCLO|PMD|
|CyclomaticComplexity|Class|Repo(PullRequestGitHubEvent.java)  |[4790-6499](https://github.com/ByteLegend/ByteLegend/blob/b1e831a83b4d3d43182014e2bf8064973d1ccf00/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/PullRequestGitHubEvent.java#L4790)        |CYCLO|PMD|
|CyclomaticComplexity|Class|Repository(PullRequestGitHubEvent.java)|[8205-9738](https://github.com/ByteLegend/ByteLegend/blob/b1e831a83b4d3d43182014e2bf8064973d1ccf00/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/PullRequestGitHubEvent.java#L8205)        |CYCLO|PMD|
|CyclomaticComplexity|Class|Repository(StarGitHubEvent.java)       |[669-2143](https://github.com/ByteLegend/ByteLegend/blob/b1e831a83b4d3d43182014e2bf8064973d1ccf00/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/StarGitHubEvent.java#L669)          |CYCLO|PDM|
|CyclomaticComplexity|Class|Repository(WorkflowJobGitHubEvent.java)|[1001-2475](https://github.com/ByteLegend/ByteLegend/blob/b1e831a83b4d3d43182014e2bf8064973d1ccf00/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/WorkflowJobGitHubEvent.java#L1001)          |CYCLO|PMD|
|CyclomaticComplexity|Class|HeadRepository(WorkflowRunGitHubEvent.java)|[664-1619](https://github.com/ByteLegend/ByteLegend/blob/b1e831a83b4d3d43182014e2bf8064973d1ccf00/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/WorkflowRunGitHubEvent.java#L664)          |CYCLO|PMD|
|CyclomaticComplexity|Class|Repository(WorkflowRunGitHubEvent.java)           |[3282-4803](https://github.com/ByteLegend/ByteLegend/blob/b1e831a83b4d3d43182014e2bf8064973d1ccf00/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/WorkflowRunGitHubEvent.java#L3282)          |CYCLO|PMD|
|CyclomaticComplexity|Class|Repository2(WorkflowRunGitHubEvent.java)           |[4804-5765](https://github.com/ByteLegend/ByteLegend/blob/b1e831a83b4d3d43182014e2bf8064973d1ccf00/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/WorkflowRunGitHubEvent.java#L3282)          |CYCLO|PMD|
|CyclomaticComplexity|Class|CreatePullRequestResponse(CreatePullRequestResponse.java)|[68-1065](https://github.com/ByteLegend/ByteLegend/blob/b1e831a83b4d3d43182014e2bf8064973d1ccf00/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/response/CreatePullRequestResponse.java#L68)          |CYCLO|PDM|
|CyclomaticComplexity|Class|Repo2(CreatePullRequestResponse.java)           |[7507-9095](https://github.com/ByteLegend/ByteLegend/blob/b1e831a83b4d3d43182014e2bf8064973d1ccf00/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/response/CreatePullRequestResponse.java#L7507)     |CYCLO|PMD|
|CyclomaticComplexity|Class|GetPullRequestResponse(GetPullRequestResponse.java)           |[68-1065](https://github.com/ByteLegend/ByteLegend/blob/b1e831a83b4d3d43182014e2bf8064973d1ccf00/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/response/GetPullRequestResponse.java#L68)          |CYCLO|PMD|
|CyclomaticComplexity|Class|WhoAmIResponse(WhoAmIResponse.java)           |[57-868](https://github.com/ByteLegend/ByteLegend/blob/b1e831a83b4d3d43182014e2bf8064973d1ccf00/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/response/WhoAmIResponse.java#L57)          |CYCLO|PMD|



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
|    SimplifyBooleanExpressions        |           |CommitStatusGitHubEvent.java     |[337](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CommitStatusGitHubEvent.java)          |                         | PMD                                   |
| SimplifyBooleanExpressions                    |           | CommitStatusGitHubEvent.java            | [1025](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CommitStatusGitHubEvent.java)          |                         | PMD                                   |
| SimplifyBooleanExpressions                   |           |  CommitStatusGitHubEvent.java          |  [1275](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CommitStatusGitHubEvent.java)          |                         |  PMD                                  |
| SimplifyBooleanExpressions                   |           | CommitStatusGitHubEvent.java            | [1595](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CommitStatusGitHubEvent.java)          |                         |    PMD                |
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
|   LawOfDemeter         |           |             | [204](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CommitStatusGitHubEvent.java)          |                         | PMD                    |
|   LawOfDemeter         |           |             | [1214](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CommitStatusGitHubEvent.java)           |                         | PMD                    |
|   LawOfDemeter         |           |             | [1654](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CommitStatusGitHubEvent.java)          |                         |  PMD                   |
| Sibling Duplication           |           |             | [125](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/WorkflowJobGitHubEvent.java)          |                         |    InCode                |
| Sibling Duplication           |           |              | [1654](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/PullRequestGitHubEvent.java)         |                         |      Incode              |
|            |           |             |          |                         |                    |


**Defectos entre clases – Responsabilidad**

| C1 | C2 | C3 | C4 | C5 | C6 |  
|------------|-----------|-------------|----------|-------------------------|--------------------|  
| CouplingBetweenObjects|Class|PullRequestGitHubEvent.java| [2](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/PullRequestGitHubEvent.java#L2) |CBO | PMD | 
|CouplingBetweenObjects|Class |PullRequestWithCommentsResponse.java |[2](https://github.com/ByteLegend/ByteLegend/blob/b1e831a83b4d3d43182014e2bf8064973d1ccf00/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/query/PullRequestWithCommentsResponse.java#L2) | CBO | PMD| 
|CouplingBetweenObjects|Class |CreatePullRequestResponse.java |[2](https://github.com/ByteLegend/ByteLegend/blob/b1e831a83b4d3d43182014e2bf8064973d1ccf00/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/response/CreatePullRequestResponse.java#L2) | CBO | PMD| 
|CouplingBetweenObjects|Class |GetPullRequestResponse.java |[2](https://github.com/ByteLegend/ByteLegend/blob/b1e831a83b4d3d43182014e2bf8064973d1ccf00/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/response/GetPullRequestResponse.java#L2) | CBO | PMD| 
| NPathComplexity | | [140](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/PullRequestGitHubEvent.java) | Npath | PMD |  
| CyclomaticComplexity|Method| hasCode()|[554](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/StarGitHubEvent.java#L554) | VG-CYCLO | PMD | 
| | | | | | | 



**Defectos entre clases- Adecuación al cambio**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|  CouplingBetweenObjects          |           |   [2](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CreatePullRequestResponse.java)            |          |   CBO|                    |PMD                       
|   LawOfDemeter         |           |  [1414](https://github.com/ByteLegend/ByteLegend/blob/master/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/PullRequestGitHubEvent.java)            |          |    | PMD                                          |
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
|CognitiveComplexity|Method|equals(Object)(CheckRunGitHubEvent.java)|[5891](https://github.com/ByteLegend/ByteLegend/blob/b1e831a83b4d3d43182014e2bf8064973d1ccf00/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CheckRunGitHubEvent.java#L5891)|              |PMD|
|CognitiveComplexity|Method|hashCode()(CommitStatusGitHubEvent.java)|[4031](https://github.com/ByteLegend/ByteLegend/blob/b1e831a83b4d3d43182014e2bf8064973d1ccf00/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CommitStatusGitHubEvent.java#L4031)|           |PMD|
|CognitiveComplexity|Method|equals(Object)(CommitStatusGitHubEvent.java)|[4111](https://github.com/ByteLegend/ByteLegend/blob/b1e831a83b4d3d43182014e2bf8064973d1ccf00/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/CommitStatusGitHubEvent.java#L4111)|           |PMD|
|CognitiveComplexity|Method|equals(Object)(PullRequestGitHubEvent.java) * |[4691](https://github.com/ByteLegend/ByteLegend/blob/b1e831a83b4d3d43182014e2bf8064973d1ccf00/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/PullRequestGitHubEvent.java#L4691)|            |PMD|
|CognitiveComplexity|Method|toString()(PullRequestGitHubEvent.java) * |[5968](https://github.com/ByteLegend/ByteLegend/blob/b1e831a83b4d3d43182014e2bf8064973d1ccf00/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/PullRequestGitHubEvent.java#L5968)|            |PMD|
|CognitiveComplexity|Method|hasCode()(PullRequestGitHubEvent.java) * |[6312](https://github.com/ByteLegend/ByteLegend/blob/b1e831a83b4d3d43182014e2bf8064973d1ccf00/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/PullRequestGitHubEvent.java#L6312)|            |PMD|
|NcssCount|Method|toString()(PullRequestGitHubEvent.java) * |[7678](https://github.com/ByteLegend/ByteLegend/blob/b1e831a83b4d3d43182014e2bf8064973d1ccf00/server-shared/json-model/src/main/java/com/bytelegend/app/jsonmodel/generated/event/PullRequestGitHubEvent.java#L7678)| NCSS       |PMD|

* Por repetirse las clases con pequeñas variaciones  Repo, Repo2,  Repository y Repository2 los metodos equals, hashCode, toString tienen los mismos defectos solo se ponen algunos ejemplos. A = NAC/NTC=0 por ser NAC=0 en casi todas las clases, falta de clases Abstractas.
