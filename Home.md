Welcome to the spring-jpa wiki!

## Table of Context
     
+ [What is JPA?](https://github.com/UlascanKilic/spring-jpa/wiki/Home/_edit#what-is-jpa)
+ [What is Hibernate?](https://github.com/UlascanKilic/spring-jpa/wiki/Home/_edit#what-is-hibernate)
+ [Entity Life Cycle](https://github.com/UlascanKilic/spring-jpa/wiki/What-is-JPA%3F)
+ [Recap]()
  - [Normalization in Databases](https://github.com/UlascanKilic/spring-jpa/wiki/What-is-JPA%3F)
    * [1-1 Relation]()
    * [1-n Relation]()
    * [n-n Relation]()
  - [Directional-Bidirectional Relation](https://github.com/UlascanKilic/spring-jpa/wiki/What-is-JPA%3F)
    * [Directional Relation]()
    * [Bidirectional Relation]()
+ [Most Used Annotations]()
  - [@Entity]()
  - [@Table]()
  - [@Id]()
  - [@GeneratedValue]()
  - [@Column]()
  - [@Enumerated]()
  - [@JoinColumn]()
  - [@OneToOne]()
  - [@OneToMany]()
  - [@ManyToOne]()
  - [@ManyToMany]()
  - [@Inheritance]()
  - [@SuperBuilder]()
  - [@MappedSuperclass]()
  - [@Embeddable]()
  - [@EmbeddedId]()
 + [OneToOne Relation]()
 + [OneToMany Relation]()
 + [ManyToMany Relation With Join Table]()
 + [ManyToMany Relation With Composite Key]()
 + [Inheritance With Entities]()

***

## What is JPA? ##

**Java Persistence API** (JPA) materializes as a defining Java specification, which proves valuable in the persistence of data between Java objects and relational databases. JPA serves as a connective tissue between object-oriented domain models and relational database systems, streamlining data storage and retrieval.

***

## What is Hibernate? ##

Hibernate is an object-relational mapping (ORM) framework for Java applications that provides an efficient way to interact with relational databases. It simplifies the task of storing, retrieving, and manipulating data in the database by mapping Java objects to database tables and vice versa. Hibernate is an open-source framework that automates much of the repetitive database-related code, allowing developers to focus on business logic instead.
<details>
<summary> Jpa and Hibernate Architecture</summary>

![](https://raw.githubusercontent.com/UlascanKilic/spring-jpa/main/images/jpa-hibernate-arch.png)

</details>

***


<details>
<summary>Registering a User</summary>

```
curl --location --request POST 'localhost:9004/api/auth/register' \
--header 'Content-Type: application/json' \
--data-raw '{
    "email": "amangarg1995sep@gmail.com",
    "password": "amangarg",
    "registerAsAdmin": true
}'
```

> ⚠️ If you re-register an email twice, you'll get the "email in use" error

</details>


