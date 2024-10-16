
    flowchart TD
    Start --> StartSpillet
    StartSpillet --> TilfaeldigtTal
    TilfaeldigtTal --> SkrivSvar
    SkrivSvar --> TjekSvar
    TjekSvar --> VisRigtige
    VisRigtige --> Slut

    Start([Start])
    StartSpillet([Start spillet])
    TilfaeldigtTal([Skriv et tilfældigt tal])
    SkrivSvar([Skriv dine svar])
    TjekSvar([Tjek svar])
    VisRigtige([Vis antal rigtige])
    Slut([Slut])
