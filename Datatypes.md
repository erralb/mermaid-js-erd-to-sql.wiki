# Data types

- The following generic data types will be converted as follow :

| Mermaid   | SQL           |
| --------- | ------------- |
| string    | VARCHAR(255)  |
| int       | INT           |
| date      | DATE          |
| datetime  | DATETIME      |
| timestamp | TIMESTAMP     |
| float     | FLOAT         |
| bool      | BOOLEAN       |

- Instead of generic data type, you can directly use SQL data types in your Mermaid file. For exemple :

```
    Customer {
        MEDIUMINT(4) customerId PK
        VARCHAR(32) name
        BLOB email
        TINYTEXT address
        ENUM() enum
    }
```
- The data type will be left as is. 

