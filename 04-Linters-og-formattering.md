# 04 Linters og Formattering

Standardiser kodekvalitet og formattering på tværs af projekter med følgende værktøjer:



##  Linters

| Sprog | Værktøj          | Beskrivelse                                                      |
|-------|------------------|------------------------------------------------------------------|
| JS/TS | ESLINT           | Fanger syntaksfejl, dårlig praksis og stilafvigelser             |
| CSS   | Stylelint        | Validerer CSS/SCSS mod konventioner og fejl                      |
| SQL   | SQLFluff         | Linter og formatter til SQL med support for forskellige dialects |
| C#    | Roslyn Analyzers | Indbygget i Visual Studio, kan udvides med custom rules          |


## Formatteringsværktøjer




## ⚙️ Automatisk formatering

- Brug **Husky** til pre-commit hooks:
  - Kør `eslint --fix`, `prettier --write`, `stylelint`, `sqlfluff lint` før commits
  - Eksempel `.husky/pre-commit`:
    ```bash
    #!/bin/sh
    . "$(dirname "$0")/_/husky.sh"

    npm run lint
    npm run format
    ```

- Brug **lint-staged** til kun at formatere ændrede filer:
  ```json
  {
    "lint-staged": {
      "*.ts": ["eslint --fix", "prettier --write"],
      "*.css": ["stylelint --fix"],
      "*.sql": ["sqlfluff fix"]
    }
  }