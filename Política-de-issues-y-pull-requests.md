Para sugerir e integrar cambios en este proyecto, deben seguirse las directrices aquí expuestas.

En cuanto a la creación de **issues**, se deberán emplear las plantillas disponibles en el repositorio. Éstas son: Bug, Regla de negocio, Petición de cambio, Requisito de información, Caso de uso, Historia de usuario o Resultado del análisis de SonarCloud. Se pueden crear sub-issues a partir de las historias de usuario, en cuyo caso no se exige utilizar ninguna de estas plantillas, pero sí se recomienda.

***

* **Asociar cada issue a las pull requests** que integren cambios relacionados con ella.
* No hará falta asignar cada issue al desarrollador encargado de resolverla, ya que actualmente este proyecto es individual y no admite contribuciones externas hasta que sea evaluado; por tanto, todas las issues estarán a cargo de la misma persona.

***

* Asignar una prioridad **(Critical, High, Medium o Low)** a cada issue mediante el project board del repositorio.
* Asignar un estado **(Not started, Planning, Building, Testing, Complete)** a cada issue mediante el project board del repositorio.

***

En cuanto a las **pull requests** que integren cambios en la rama principal, todas deberán nombrarse igual que la issue a la que hacen referencia. Si, por ejemplo, la PR no resuelve una issue completa, sino que integra parte del código necesario para completarla, el nombre de la PR puede incluir de forma breve qué parte de la issue se está resolviendo. Por ejemplo, si para completar una issue que se llama `[HU] Iniciar sesión` se ha dividido el trabajo en la creación de datos de prueba, el desarrollo del backend y el desarrollo de la interfaz de usuario, la pull request que integra los datos de prueba en la rama `main` debería llamarse `[HU] Iniciar sesión - Datos prueba`.

Las PRs deberían incluir una descripción detallada de los cambios que se quieren integrar, pero no es obligatorio. También debería pasar con éxito la *build* de integración; sin embargo, si esto no se cumple, se puede "arreglar" con pull requests posteriores.

Las descripciones de las pull requests deberán estar redactadas en **inglés**. Las issues deberán estar nombradas y descritas en **castellano**. Sin embargo, el inglés también es aceptado, especialmente si no se utiliza una plantilla de issue.