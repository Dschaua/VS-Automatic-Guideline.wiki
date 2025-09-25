## PascalCase til klasser, funktioner og komponenter 

### C# 

    public class UserProfile { }

    public void CalculateTotal() { }

    const LoginForm = () => { ... }

## camelCase til variabler og parametre

### C# 

    string userName; 

    void GetUser(int userId) { ... } 

## _camelCase til private fields i C# 

### C# 

    private readonly IUserService _userService; 

## snake_case til SQL-tabeller og kolonner 

### SQL 

    SELECT first_name FROM user_profile; 

## PascalCase for enum-navne og deres medlemmer: 
    public enum UserRole
    {
        Admin,
        Editor,
        Viewer
    }


## Kommentarstruktur: 

### C# 
    /// <summary>
    /// Henter brugerens profil baseret på ID.
    /// </summary>
    /// <param name="id">Brugerens unikke ID.</param>
    /// <returns>Et User-objekt med profiloplysninger.</returns>
    public User GetUser(int id) { ... }

    /// <summary>
    /// Gemmer ændringer i databasen.
    /// </summary>
    /// <remarks>
    /// Denne metode kalder SaveChangesAsync på DbContext.
    /// </remarks>
    public async Task SaveAsync() { ... }


### JS/TS: 
    /**
    * Henter brugerdata fra API.
    * @param id - Brugerens ID.
    * @returns Promise med brugerdata.
    */
    async function fetchUser(id: string): Promise<User> { ... }

    /**
    * Validerer en JWT-token.
    * @param token - JWT-token som skal valideres.
    * @returns Boolean der angiver om token er gyldig.
    */


### TypeScript 

    /** Henter brugerdata fra API */ 

    function fetchUser(id: string): Promise<User> { ... } 

### CSS

    /** Centrerer indholdet */ 

    .container { 

    display: flex; 

    justify-content: center; 

    } 