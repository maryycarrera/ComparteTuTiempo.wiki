Los commits subidos al repositorio de ComparteTuTiempo deben cumplir con la sintaxis propuesta por [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/):

```
<tipo>[alcance opcional]: <descripción>

[cuerpo opcional]

[pie(s) de commit opcional]
```

Si el commit resuelve o contribuye a una issue, se debe indicar el número de la misma en el pie del commit.

Los tipos de cambios pueden ser:
* `feat`: Para la implementación de una nueva funcionalidad. Ejemplo: **feat: add Google authentication**
* `fix`: Para la corrección de errores o bugs. Ejemplo: **fix: fix user validation error**
* `docs`: Para cambios en la documentación (README, guías, etc.). Ejemplo: **docs: update usage guide**
* `style`: Para cambios que no afectan la funcionalidad (espacios, formato, comas, etc.). Ejemplo: **style: fix indentation formatting**
* `refactor`: Para cambios en el código que mejoran su estructura o rendimiento, pero no cambian su funcionalidad. Ejemplo: **refactor: optimize authentication flow**
* `test`: Para añadir o modificar pruebas (tests) en el código. Ejemplo: **test: add test for user endpoint**
* Otros tipos admitidos: `build`, `chore`, `ci`, `perf`, entre otros.

Para indicar que un commit implementa un cambio importante, hay dos opciones (pueden usarse juntas):
* Comenzar el footer con `BREAKING CHANGE:`.
* Incluir `!` después del tipo/alcance.
Los _breaking changes_ pueden introducirse con commits de cualquier tipo.

Los commits deberán ser escritos en **inglés**.

**Algunos ejemplos:**

```
feat: allow provided config object to extend other configs

BREAKING CHANGE: `extends` key in config file is now used for extending other config files
```

```
feat(api)!: send an email to the customer when a product is shipped
```

```
fix: prevent racing of requests

Introduce a request id and a reference to latest request. Dismiss
incoming responses other than from latest request.

Remove timeouts which were used to mitigate the racing issue but are
obsolete now.

Reviewed-by: Z
Refs: #123
```
