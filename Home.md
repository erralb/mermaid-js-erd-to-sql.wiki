# Welcome to the Mermaid to SQL wiki

This VSCode extension is in early development stage and is a work in progress.

Suggestions and report of issues are most welcome !

# Why this extension ?

I teach databases at university.

For beginners, I find it complicated to have to learn various tools for designing, diagramming and interacting with DBMS (Database Management Systems).

I decided to create this extension in order to use only VSCode for :

- Designing Entity-Relationship diagrams with [MermaidJS](https://mermaid.js.org/syntax/entityRelationshipDiagram.html)
- Converting Mermaid code to SQL with this extension
- Use other VSCode extensions to interact with databases, like the excellent [MySQL](https://marketplace.visualstudio.com/items?itemName=cweijan.vscode-mysql-client2) extension
- Text only allows for an easier versionning and collaboration using Git

# Known issues

- For now, the Mermaid ERD markdown does not allow for attributes to be optional or to set auto-incrementation. I might try to extend the Mermaid parser in a future release
- It is also not possible to define data types like ENUM and SET correctly, as Mermaid will throw an error when adding values

# Additional resources

- To work with Mermaid diagrams markdown in VSCode, I personnally use the [Markdown Preview Enhanced](https://marketplace.visualstudio.com/items?itemName=shd101wyy.markdown-preview-enhanced) and [Mermaid syntax highlighting](https://marketplace.visualstudio.com/items?itemName=bpruitt-goddard.mermaid-markdown-syntax-highlighting) VSCode extensions
- If you like this extension and would like to help fund the development, you can donate on Paypal [here](https://www.paypal.com/donate/?business=N7GYE3CEKJHN8&no_recurring=0&currency_code=EUR) or by scanning this QR code :

![Paypal QR Code](images/Paypal-QR-code.png)

# Enjoy !
