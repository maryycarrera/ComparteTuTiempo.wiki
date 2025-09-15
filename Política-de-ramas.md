Deberá seguirse la siguiente política para la creación y nombrado de ramas:

* La rama principal del proyecto será la rama `main`, a la que se integrarán los cambios del resto de ramas.

***

* Por cada **Bug** reportado mediante issues, se creará sólo una rama con la siguiente nomenclatura: `bug/nombre-del-bug`.
* Por cada **Petición de Cambio** solicitada mediante issues, se creará sólo una rama con la siguiente nomenclatura: `change/nombre-del-cambio`.
* Por cada requisito pendiente planificado en forma de issues de tipo **Regla de Negocio, Requisito de Información, Caso de Uso o Historia de Usuario**, se creará al menos una rama con la siguiente nomenclatura: `feature/nombre-del-requisito`. Si se quiere crear más de una rama para alguna de estas issues, con el fin de garantizar la atomicidad de los commits y la integración continua, la nomenclatura deberá ser `feature/nombre-del-requisito/nombre-de-la-funcionalidad`. Tanto el nombre del requisito como de la funcionalidad deberán ser breves.
* Por cada **Resultado del análisis de SonarCloud** registrado mediante issues, se creará sólo una rama con la siguiente nomenclatura: `sonar/nombre-de-la-issue`.

***

* Para integrar los cambios a la rama `main`, se hará creando pull requests, que deberán ser revisadas exhaustivamente por el autor antes de _mergearse_. Dado que este proyecto es individual, no hay otros desarrolladores que puedan aprobar las PRs pendientes. Por tanto, se va a sustituir dicha aprobación por una revisión por parte de Copilot. Deberá procurarse que la build de integración pase con éxito.
* Una vez se integre una rama con la `main`, dicha rama será **borrada**.

Todos los nombres de las ramas deberán estar escritos en **inglés**, en minúsculas y separados por guiones.