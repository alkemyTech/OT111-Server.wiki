
* Convención de nomenclatura de campos de tabla de base de datos -> [Ver](https://programmerclick.com/article/4042413191/)

* Tutoriales de postgresql -> [Ver](https://www.postgresqltutorial.com/)

* columna id generador -> [ver](https://www.postgresqltutorial.com/postgresql-identity-column/)

campos para auditoria:

* `created_date             timestamptz(0) NOT NULL DEFAULT NOW(),`
* `created_by               varchar(100) NULL,`
* `modified_date            timestamptz(0) NULL,`
* `modified_by              varchar(100) NULL,`
* `deleted                  bool         NOT NULL DEFAULT FALSE,`

Nombres de script

V0.1__user.sql