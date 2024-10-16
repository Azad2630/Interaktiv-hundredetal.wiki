```mermaid
flowchart TB
    A([Start]) --> B[Start spillet]
    B --> C[Generer tilfældige tal fra 1-100 ]
    C --> D[/Skriv dine svar/]
    D --> E[Validere input]
    E --> F[/Vis rigtig og forkert svar til bruger/]
    F --> G{Start nyt spil}
    G --YES--> B
    G --NO--> H([Slut])


style A fill:#5ce65c,color:black
style H fill:#5ce65c,color:black

style B fill:#5BBEFA,color:black
style C fill:#5BBEFA,color:black
style E fill:#5BBEFA,color:black

style G fill:#ffeb3b,color:black
linkStyle 6 stroke:#00ff00,stroke-width:2px
linkStyle 7 stroke:#ff0000,stroke-width:2px

style D fill:#add8e6,color:black
style F fill:#dda0dd,color:black
```

