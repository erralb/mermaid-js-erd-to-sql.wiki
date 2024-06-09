# Working with relationships, primary keys (PK) and foreign keys (FK)

- Entity-Relationships diagrams do not need to indicate foreign keys (FK) in the attributes' list
- The extension will automatically generate foreign keys from your relationships' definitions
- If FK are present in the markdown, and the column name is the same as the Primary Key (PK) it references, then the column will be used as FK
- In the following exemple, except for the `Test3` entity, no FKs are defined :

```mermaid
---
title: MermaidERDToSQLTest
---
erDiagram

    Test1 {
        int pk11 PK
        int pk12 PK
    }

    Test2 {
        int pk21 PK
    }

    Test3 {
        int pk31 PK
        int pk11 PK, FK
        int pk12 PK, FK
    }

    Test4 {
        int pk41 PK
    }

    Test1 ||--o{ Test2 : test12
    Test1 ||--o{ Test3 : test13
    Test1 }o--o{ Test4 : test14

```

- In this exemple :
  - the two FK attributes of the `Test3` entity `pk11` and `pk12` have the same name as in the `Test1` entity
  - The relationship `Test1 ||--o{ Test3 : test13` seems to indicate that these two FKs are referencing the `Test1` PK
  - The `Test2`and `Test4` entity do not indicate FKs, but their relationships are indicating a one to many and a many to many relationships
- The resulting generated SQL code will be :

```sql
-- SQL script generated from Mermaid JS ERD to SQL
-- Schema: MermaidERDToSQLTest

CREATE TABLE Test1 (
    pk11 INT,
    pk12 INT,
    PRIMARY KEY (pk11,pk12)
);

CREATE TABLE Test2 (
    pk21 INT,
    pk11 INT,
    pk12 INT,
    PRIMARY KEY (pk21),
    FOREIGN KEY(pk11, pk12) REFERENCES Test1(pk11, pk12)
);

CREATE TABLE Test3 (
    pk31 INT,
    pk11 INT,
    pk12 INT,
    PRIMARY KEY (pk31,pk11,pk12),
    FOREIGN KEY(pk11, pk12) REFERENCES Test1(pk11, pk12)
);

CREATE TABLE Test4 (
    pk41 INT,
    PRIMARY KEY (pk41)
);

CREATE TABLE Test1_Test4_test14 (
    pk11 INT,
    pk12 INT,
    pk41 INT,
    PRIMARY KEY (pk11,pk12,pk41),
    FOREIGN KEY(pk11, pk12) REFERENCES Test1(pk11, pk12),
    FOREIGN KEY(pk41) REFERENCES Test4(pk41)
);

```

- The `Test3` FKs have been used to reference `Test1` for the one to manny relatioship
- FKs `pk11` and `pk12` have automatically been generated and added to the `Test2` table definitiion as a composite FK to represent the one to many relationship with `Test1`
- A join table `Test1_Test4_test14` (Using a combination of Entity1 name, Entity2 name, Relationship name for table name) has been generated with a composite PK and correct FKs to represent the many to many relationship


# Relationships only diagrams

- It is possible with Mermaid to diagram only relationships, without defining the entities or adding attributes :
- Mermaid Markdown Code :

```
---
title: MermaidERDToSQLRelationshipsTest
---
erDiagram

    Test1 ||--o{ Test2 : test12
    Test1 ||--o{ Test3 : test13
    Test1 }o--o{ Test4 : test14

```

- Resulting diagram :

```mermaid
---
title: MermaidERDToSQLRelationshipsTest
---
erDiagram

    Test1 ||--o{ Test2 : test12
    Test1 ||--o{ Test3 : test13
    Test1 }o--o{ Test4 : test14

```

- In this case, the extension will only generate empty tables :

```sql
-- SQL script generated from Mermaid JS ERD to SQL
-- Schema: MermaidERDToSQLRelationshipsTest

CREATE TABLE Test1
);

CREATE TABLE Test2
);

CREATE TABLE Test3
);

CREATE TABLE Test4
);

CREATE TABLE Test1_Test4_test14
);
```

- In a future release, there might be an option to automatically generate PKs and FKs from table names, but I do not see this case as very useful
