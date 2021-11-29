[Difference Between @JoinColumn and mappedBy](https://www.baeldung.com/jpa-joincolumn-vs-mappedby)

### Convenciones:
* las entidades van a tener sufijo Entity
* En entidades:
 > en campos String not null agregamos validador con anotacion @NotEmpty  de javax.validation.constraints.NotEmpty; (agregada dependencia hibernate-validator). 

> en campos con otro tipo de dato no primitivo y que no esten por defecto en BD usamos validador @NotNull.



### Tutoriales varios
* [Using Java 8 Date and Time classes](https://jdbc.postgresql.org/documentation/head/8-date-time.html)
* [Tutorial Soft deleted link](https://www.baeldung.com/spring-jpa-soft-delete) 
* [Explicación de la anotación de @JoinColumn](https://www.baeldung.com/jpa-join-column)
* [Tutorial de anotación de uno a muchos de Hibernate](https://www.baeldung.com/hibernate-one-to-many)