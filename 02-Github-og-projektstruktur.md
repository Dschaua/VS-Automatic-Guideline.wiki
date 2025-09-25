## Folderstruktur: 


    /src              → Kodebase (komponenter, services, utils, etc.)
    /tests            → Enhedstests og integrationstests
    /docs             → Dokumentation, arkitekturdiagrammer, beslutningslog
    /public           → Statisk indhold (favicon, index.html, billeder)
    /migrations       → Databaseændringer (f.eks. EF Core eller Prisma)
    /scripts          → CLI scripts, engangsopgaver, seeders
    /config           → Konfigurationsfiler (f.eks. webpack, eslint)
    /types            → Globale TypeScript-typer og interfaces
    /assets           → Ikoner, billeder, fonts
    /hooks            → Custom React hooks
    /components       → UI-komponenter
   
 

## .gitignore: 
    Generér via gitignore.io 

## Commit-beskeder: 

    feat: tilføj brugerrettigheder 
    fix: ret fejl i menu 
    refactor: flyt WinCompasValues til Domain 
    docs: opdater README 
 

## Branching-strategi: 

    main, develop, feature/xyz, fix/xyz 

<p align="center">
  <img src="https://github.com/Dschaua/VS-Automatic-Guideline/blob/main/VSA_Git_Flow.drawio.png" />
</p>



## Pull request-proces: 
Krav:
* Merge kun via Pull Request
* Kræv mindst én godkendelse (code review)
* Beskriv formål og ændringer
* Link til relevant issue eller task
* Brug beskrivende titel og commit-beskeder

### Pull Request Tjekliste

- [ ] Har du testet ændringerne manuelt?
- [ ] Er der tilføjet eller opdateret automatiske tests?
- [ ] Er der opdateret dokumentation (README, comments, etc.)?
- [ ] Er der breaking changes? Hvis ja, er de dokumenteret?
- [ ] Er PR'en linket til en relevant issue eller task?
- [ ] Har du fået mindst én godkendelse?


## Release-proces

    Brug semantic versioning
    Automatisér changelog med f.eks. standard-version eller release-it
    Tag releases med git tag v1.2.3

