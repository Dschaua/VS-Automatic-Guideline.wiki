## Miljøvariabler

### Development


- Gem credentials i `.env`-filer
- Ignorér dem i `.gitignore`
- Brug passende værktøjer:
  - dotenv (Node.js)
  - Environment.GetEnvironmentVariable (C#)
  - process.env (JS/TS)


>       DATABASE_URL=postgres://user:password@host:port/db
>       API_KEY=your-api-key`

### Production

Brug Bitwarden Implementation
      https://github.com/VS-Automatic-A-S/BitwardenSecrets

* Organiser Secretsmanager I projekter - navngiv dem så det er til at forstå deres use case
* Sørg for kun de relevante maskin konti er valgt.
* Sørg for at system miljø variabler er sat op korrekt.

## Testmiljøer

* Brug dummy credentials eller mock services i testmiljøer
* Aldrig rigtige API-nøgler i test eller staging
* Brug steder så som [Mockaroo](https://www.mockaroo.com/) 

## Best Practices

* Roter adgangskoder og nøgler regelmæssigt
* Brug stærke, unikke adgangskoder genereret af Bitwarden
* Aktivér 2FA hvor muligt
* Begræns adgang via least privilege-princippet

