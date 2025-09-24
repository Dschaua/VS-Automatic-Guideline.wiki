# Coding Convention Wiki

Velkommen til organisationens coding convention. Her finder du retningslinjer og eksempler for god kodepraksis.
# 🧾 De Ti Bud for Kodekonventioner

### 1️⃣ Du skal navngive din kode med klarhed og konsistens  
Brug `PascalCase` til klasser og metoder, `camelCase` til variabler og parametre, og `snake_case` til SQL-tabeller og kolonner.

---

### 2️⃣ Du skal kun kommentere, når det er nødvendigt  
Skriv kommentarer der øger forståelsen. Brug XML-docs i C#, JSDoc i JS/TS og blokkommentarer i CSS.

---

### 3️⃣ Du skal strukturere dit projekt med formål  
Organisér mapper som `src/`, `tests/`, `docs/`, `public/` og `migrations/`. Hold din `.gitignore` opdateret og relevant.

---

### 4️⃣ Du skal committe med mening  
Brug tydelige commit-beskeder:  
`feat:`, `fix:`, `refactor:`, `docs:` – og følg en branching-strategi der fremmer klarhed og kontrol.

---

### 5️⃣ Du må ikke afsløre credentials  
Gem adgangskoder og API-nøgler i Bitwarden. Commiter aldrig hemmeligheder til dit repository.

---

### 6️⃣ Du skal lint’e og formatere din kode  
Brug ESLint, Prettier, Stylelint, SQLFluff og `.editorconfig`. Automatisér formatering før commits.

---

### 7️⃣ Du skal teste din kode grundigt  
Skriv unit- og integrationstests. Sørg for at al kode består CI/CD pipelines før den merges.

---

### 8️⃣ Du skal håndtere fejl med ynde  
Fang exceptions, log dem meningsfuldt, og undgå tomme `catch`-blokke.

---

### 9️⃣ Du skal dokumentere og onboarde med omhu  
Vedligehold en klar `README.md`, onboarding-guide og intern wiki. Hjælp nye udviklere godt i gang.

---

### 🔟 Du skal undgå synden af dårlig kode  
Undgå magiske tal, duplikeret logik og “God Classes”. Refaktorer ofte og review med venlighed.


## Indhold

- [01 - Kodeformat og navngivning](01‐Kodeformat‐og‐navngivning)
- [02 - Github og projektstruktur](02-Github-og-projektstruktur)
- [03 - Credentials og Bitwarden](03-Credentials-og-Bitwarden.)
- [04 - Linters og formattering](04-Linters-og-formattering)
- [05 - Testing og CI/CD](05-Testing-og-CI/CD)
- [06 - Fejlhåndtering og logging](06-Fejlhåndtering-og-logging)
- [07 - Dependency Injection og arkitektur](07-Dependency-Injection-og-arkitektur)
- [08 - Sikkerhed og best practices](08-Sikkerhed-og-best-practices)
- [09 - Performance og async](09-Performance-og-async)
- [10 - Dokumentation og onboarding](10-Dokumentation-og-onboarding)
- [11 - Code review og feedback](11-Codereview-og-feedback)
- [12 - Versionsstyring og releases](12-Versionsstyring-og-releases)
- [13 - Frontend konventioner](13-Frontend-konventioner)
- [14 - Backend konventioner](14-Backend-konventioner)
- [15 - Anti-patterns](15-Anti-patterns)