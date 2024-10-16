```mermaid
flowchart TB
    A([Start]) --> B[Start spillet]
    B --> C[Generer tilfældige tal fra 1-100 ]
    C --> D[/Skriv dine svar/]
    D --> E[Validere input]
    E --> F[/Vis rigtig og forkert svar til bruger/]
    F --> G("Start nyt spil")
    G --Yes--> B
    G --No--> H([Slut])
```

