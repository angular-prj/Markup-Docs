## **Titel:**  
**Van Delphi naar PHP – Een snelle en efficiënte overstap voor Delphi-ontwikkelaars**

### **Doelgroep:**  
Ervaringsrijke Delphi-ontwikkelaars die hun kennis willen uitbreiden naar webontwikkeling met PHP, zonder te verdwalen in basisprogrammeerconcepten.

---

## **Inhoudsopgave (voorstel)**

### **Deel 1: Fundamenten – Vergelijken en omzetten**
1. **Waarom PHP? Wat verandert er?**  
   - Van desktop naar web: stateless vs. stateful  
   - Rol van de server, HTTP, en request/response-cyclus

2. **Syntaxis in een oogopslag**  
   - Variabelen, types, en typecoërcie (vs. strikte typing in Delphi)  
   - Commentaar, blokken, en bestandsstructuur  
   - Vergelijkingstabel: Delphi ↔ PHP

3. **Control structures & loops**  
   - `if`, `case` → `if`, `switch`  
   - `for`, `while` – gelijkenissen en subtiele verschillen

---

### **Deel 2: Objectgeoriënteerd programmeren (OOP)**
4. **Klassen en objecten**  
   - Class-declaratie, constructors, properties en methods  
   - Zichtbaarheid: `private`, `protected`, `public`  
   - Verschil tussen `self::` en `$this->`

5. **Overerving en interfaces**  
   - Van `TObject` naar `extends` en `implements`  
   - Abstracte klassen en traits

6. **Namespaces vs. units**  
   - Modulariteit in PHP met namespaces  
   - Autoloading met PSR-4 (en vergelijking met `uses`)

---

### **Deel 3: Typische Delphi-concepten in PHP-context**
7. **Strings en arrays**  
   - Strings: mutability, encoding (UTF-8!)  
   - Arrays: associatieve arrays als vervanging voor `TStringList`, `TDictionary`, etc.

8. **Functies en procedures**  
   - Return types, default parameters, variadic functions  
   - Anonieme functies / closures

9. **Foutafhandeling**  
   - Van `try..except` naar `try..catch`  
   - Custom exceptions vs. `Exception`-hiërarchie

---

### **Deel 4: Praktische webontwikkeling**
10. **Van VCL naar web**  
    - Geen visuele designer – hoe denk je nu?  
    - MVC in PHP: korte intro met voorbeeld (bijv. Laravel of pure PHP)

11. **Database-verbindingen**  
    - Van `TADOConnection` naar PDO of MySQLi  
    - Prepared statements vs. parameterized queries in Delphi

12. **Sessies, cookies en state management**  
    - Hoe bewaar je toestand tussen requests?

---

### **Deel 5: Productiviteit en best practices**
13. **Tooling voor Delphi-ontwikkelaars**  
    - IDE’s (PHPStorm, VS Code), debugging (Xdebug), CLI

14. **Beveiliging op het web**  
    - XSS, CSRF, SQL-injectie – wat je *moet* weten

15. **Snelle referentiegids**  
    - Tabel: Delphi-functie → PHP-equivalent  
    - Cheat sheet met syntax, OOP, en veelvoorkomende patronen

---

### **Bijlagen**
- **Voorbeeldproject:** Een eenvoudige CRUD-app in PHP, stap voor stap  
- **Migratiechecklist:** Van desktop-app naar web-API of web-app  
- **Aanbevolen leerbronnen en frameworks**

---

## **Toon en stijl**
- **Praktisch**, niet academisch  
- **Vergelijkend**: “In Delphi doe je X, in PHP doe je Y”  
- **Code-heavy**, met duidelijke commentaar en side-by-side voorbeelden  
- **Geen flauwekul**: geen uitleg over wat een variabele is – je weet al hoe programmeren werkt

---

Wil je dat ik:
- Een specifiek hoofdstuk uitwerk?
- Een voorbeeldhoofdstuk schrijf?
- Het e-book daadwerkelijk genereer als PDF of Markdown?
- Het aanvul met oefeningen of quizzes?

Laat gerust weten hoe je verder wil!

### USER
ziet er zeer goed uit!
kan je volledig uitwerken in 1 groot pdf document aub ?

### ASSISTANT
Absoluut! Hoewel ik hier direct geen PDF-bestand kan genereren of opslaan, **kan ik het volledige e-book voor je opstellen als een enkel, kant-en-klaar Markdown-document**. Je kunt dit eenvoudig omzetten naar PDF met gratis tools zoals:

- **[Typora](https://typora.io/)** (drag-and-drop, exporteer naar PDF)  
- **[Pandoc](https://pandoc.org/)** (command line: `pandoc book.md -o Van_Delphi_naar_PHP.pdf`)  
- Of zelfs via VS Code met de “Markdown PDF”-extensie  

---

Hieronder vind je het **volledig uitgewerkte e-book in Markdown-formaat**, getiteld **“Van Delphi naar PHP”**, speciaal voor jou als ervaren Delphi-ontwikkelaar.

Je kunt alles hieronder kopiëren naar een bestand genaamd bijvoorbeeld `Van_Delphi_naar_PHP.md`, en dan naar PDF exporteren.

---

```markdown
# Van Delphi naar PHP  
## Een snelle en efficiënte overstap voor Delphi-ontwikkelaars  

*Auteur: Gegenereerd op basis van jouw profiel als Delphi-ontwikkelaar*  
*Doel: PHP leren door bekende concepten uit Delphi te vertalen*

---

## Voorwoord

Als ervaren Delphi-ontwikkelaar beschik je over jarenlange kennis van structuur, OOP, en robuuste applicatieontwikkeling. PHP lijkt misschien oppervlakkig of chaotisch, maar modern PHP (7.4+) is krachtig, strikt typable en zeer geschikt voor professionele webontwikkeling.

Dit boekje is geen algemene PHP-cursus. Het is een brug. Elke sectie vertaalt wat je al weet — uit Object Pascal — naar PHP. Geen flauwekul, geen “wat is een variabele?”, maar direct bruikbare kennis.

Veel plezier met je overstap naar het web!

---

## Deel 1: Fundamenten – Vergelijken en omzetten

### 1. Waarom PHP? Wat verandert er?

In Delphi bouw je meestal **stateful desktopapplicaties**: de gebruiker start het programma, werkt erin, en sluit af. Alles gebeurt lokaal of via een persistente verbinding.

In PHP programmeer je **stateless webapplicaties**:
- Elke HTTP-request is onafhankelijk.
- Er is geen “app” die blijft draaien — elke pagina-/API-call start PHP van nul.
- Data tussen verzoeken moet bewaard worden via sessies, cookies, databases of cache.

> 💡 Denk aan PHP als een “procedure” die elke keer opnieuw draait bij elke klik of API-call.

---

### 2. Syntaxis in een oogopslag

| Delphi (Object Pascal)            | PHP (8.2+)                       |
|-----------------------------------|----------------------------------|
| `var x: Integer;`                 | `$x = 0;`                        |
| `x := 42;`                        | `$x = 42;`                       |
| `WriteLn('Hallo');`               | `echo "Hallo\n";`                |
| `// Commentaar`                   | `// Commentaar` of `#`           |
| `(* ... *)`                       | `/* ... */`                      |
| `begin ... end;`                  | `{ ... }`                        |
| `function Add(a, b: Integer): Integer;` | `function add(int $a, int $b): int` |

#### Typen
- Delphi is **statically typed**.
- PHP is **dynamisch getyped**, maar ondersteunt sinds PHP 7 **strict typing** via `declare(strict_types=1);`.

👉 Aanbevolen: **Gebruik altijd `strict_types=1`** bovenaan elk bestand:

```php
<?php
declare(strict_types=1);

function add(int $a, int $b): int {
    return $a + $b;
}
```

Dit voelt veel vertrouwder voor Delphi-ontwikkelaars.

---

### 3. Control structures & loops

#### If-statements
```pascal
// Delphi
if x > 10 then
  WriteLn('Groot')
else
  WriteLn('Klein');
```

```php
// PHP
if ($x > 10) {
    echo "Groot\n";
} else {
    echo "Klein\n";
}
```

#### Switch
```pascal
case x of
  1: DoA;
  2: DoB;
end;
```

```php
switch ($x) {
    case 1: doA(); break;
    case 2: doB(); break;
    default: doDefault();
}
```

> ⚠️ Vergeet `break;` niet! Geen `break` = “fall-through”.

#### Loops
```pascal
for i := 1 to 10 do WriteLn(i);
while not Eof do ReadLn;
```

```php
for ($i = 1; $i <= 10; $i++) { echo "$i\n"; }
while ($condition) { /* ... */ }
```

---

## Deel 2: Objectgeoriënteerd programmeren (OOP)

### 4. Klassen en objecten

#### Delphi
```pascal
type
  TPerson = class
  private
    FName: string;
  public
    constructor Create(AName: string);
    procedure SayHello;
  end;

constructor TPerson.Create(AName: string);
begin
  inherited Create;
  FName := AName;
end;

procedure TPerson.SayHello;
begin
  WriteLn('Hallo, ik ben ', FName);
end;
```

#### PHP
```php
<?php
declare(strict_types=1);

class Person {
    private string $name;

    public function __construct(string $name) {
        $this->name = $name;
    }

    public function sayHello(): void {
        echo "Hallo, ik ben {$this->name}\n";
    }
}

// Gebruik
$person = new Person("Jan");
$person->sayHello();
```

Belangrijk:
- Constructor heet `__construct`
- Geen `inherited` nodig
- Properties worden gedeclareerd met type + zichtbaarheid

---

### 5. Overerving en interfaces

#### Delphi
```pascal
type
  IAnimal = interface
    procedure MakeSound;
  end;

  TDog = class(TInterfacedObject, IAnimal)
    procedure MakeSound;
  end;
```

#### PHP
```php
interface Animal {
    public function makeSound(): void;
}

class Dog implements Animal {
    public function makeSound(): void {
        echo "Woof!\n";
    }
}

// Of met overerving:
abstract class AnimalBase {
    abstract public function makeSound(): void;
}

class Cat extends AnimalBase {
    public function makeSound(): void {
        echo "Miauw\n";
    }
}
```

> 💡 PHP heeft **geen multiple inheritance**, maar wel **traits** als alternatief.

---

### 6. Namespaces vs. units

In Delphi gebruik je `uses` om units te importeren.

In PHP gebruik je **namespaces** en **autoloading** (PSR-4).

#### Delphi
```pascal
uses
  System.SysUtils, MyUtils;
```

#### PHP
```php
<?php
namespace MyApp\Controllers;

use MyApp\Models\User;
use Psr\Http\Message\ResponseInterface;

class UserController {
    // ...
}
```

Bestandsstructuur (PSR-4):
```
src/
  Models/
    User.php      → namespace MyApp\Models;
  Controllers/
    UserController.php → namespace MyApp\Controllers;
```

Gebruik **Composer** voor autoloading:
```json
// composer.json
{
  "autoload": {
    "psr-4": {
      "MyApp\\": "src/"
    }
  }
}
```
Voer daarna uit: `composer dump-autoload`

---

## Deel 3: Typische Delphi-concepten in PHP-context

### 7. Strings en arrays

#### Strings
- PHP-strings zijn **immutable in praktijk**, maar je kunt ze wel herdefiniëren.
- Gebruik **dubbele quotes** voor variabele interpolatie:
  ```php
  $name = "Jan";
  echo "Hallo $name"; // Werkt
  echo 'Hallo $name'; // Geeft letterlijk '$name'
  ```
- Encoding: **Altijd UTF-8**. Zorg dat je bestanden en database-verbindingen UTF-8 gebruiken.

#### Arrays
PHP-arrays vervangen veel Delphi-containers:

| Delphi                 | PHP-equivalent             |
|------------------------|----------------------------|
| `TStringList`          | `array` of `[]`            |
| `TDictionary<string, int>` | `['key' => 42]`        |
| Dynamische array       | `$arr = [1, 2, 3];`        |

Voorbeeld:
```php
$users = [
    'jan' => 32,
    'marie' => 28
];

foreach ($users as $name => $age) {
    echo "$name is $age jaar\n";
}
```

Geen `TList<T>`? Gebruik **arrays** of overweeg **`SplFixedArray`** of **collectie-bibliotheken** voor geavanceerde gevallen.

---

### 8. Functies en procedures

PHP kent geen onderscheid tussen functies en procedures. Alles is een functie, maar je kunt `void` als return-type gebruiken.

```php
// Procedure-equivalent
function logMessage(string $msg): void {
    error_log($msg);
}

// Functie
function double(int $x): int {
    return $x * 2;
}
```

#### Default parameters
```php
function greet(string $name = "Gast"): void {
    echo "Hallo, $name\n";
}
greet();        // Hallo, Gast
greet("Lieke"); // Hallo, Lieke
```

#### Anonieme functies (closures)
```php
$numbers = [1, 2, 3, 4];
$squares = array_map(fn($n) => $n * $n, $numbers);
// [1, 4, 9, 16]
```

> `fn()` is een korte syntax (PHP 7.4+), vergelijkbaar met Delphi’s inline functies.

---

### 9. Foutafhandeling

#### Delphi
```pascal
try
  RiskyOperation;
except
  on E: Exception do WriteLn(E.Message);
end;
```

#### PHP
```php
try {
    riskyOperation();
} catch (Exception $e) {
    error_log($e->getMessage());
} catch (TypeError $e) {
    // Specifieke afhandeling
}
```

- Gebruik `throw new Exception("...")` om fouten te gooien.
- Maak eigen exceptions:
  ```php
  class MyCustomException extends Exception {}
  ```

> 💡 PHP 8 introduceert `match()` en verbeterde type-errors — veel betrouwbaarder dan vroeger.

---

## Deel 4: Praktische webontwikkeling

### 10. Van VCL naar web

In Delphi sleep je visuele componenten. In PHP:
- Je **genereert HTML** (of JSON voor APIs).
- Gebruik **templates** of een framework.

Voorbeeld pure PHP (zonder framework):
```php
<?php
$users = getUsersFromDatabase(); // array van ['name' => '...']
?>
<!DOCTYPE html>
<html>
<body>
  <ul>
  <?php foreach ($users as $user): ?>
    <li><?= htmlspecialchars($user['name']) ?></li>
  <?php endforeach; ?>
  </ul>
</body>
</html>
```

> ⚠️ **Altijd `htmlspecialchars()` gebruiken** om XSS te voorkomen!

Voor serieuze projecten: overweeg **Laravel**, **Symfony**, of zelfs **slimme micro-frameworks** zoals **Slim** of **Laminas**.

---

### 11. Database-verbindingen

#### Van `TADOConnection` naar PDO

```php
<?php
declare(strict_types=1);

$pdo = new PDO(
    'mysql:host=localhost;dbname=mijnapp;charset=utf8mb4',
    'gebruiker',
    'wachtwoord',
    [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC
    ]
);

// Gebruik prepared statements!
$stmt = $pdo->prepare('SELECT * FROM users WHERE id = ?');
$stmt->execute([$userId]);
$user = $stmt->fetch();
```

Vergelijking:
- `TADOQuery` → `PDOStatement`
- `Parameters` → `?` of `:naam`
- `Open` → `execute()`
- `FieldByName` → `$row['naam']`

> ✅ **Nooit** SQL samenstellen met string concatenation! Gebruik **altijd prepared statements**.

---

### 12. Sessies, cookies en state management

Om gegevens tussen requests te bewaren:

```php
// Start sessie (bovenaan script!)
session_start();

// Opslaan
$_SESSION['user_id'] = 123;

// Ophalen
if (isset($_SESSION['user_id'])) {
    $userId = $_SESSION['user_id'];
}

// Cookie (client-side)
setcookie('theme', 'dark', time() + 3600); // 1 uur
$theme = $_COOKIE['theme'] ?? 'light';
```

> 🔒 Sessies zijn server-side en veilig (geen gevoelige data in cookies!).

---

## Deel 5: Productiviteit en best practices

### 13. Tooling voor Delphi-ontwikkelaars

- **IDE**: PHPStorm (beste ondersteuning voor OOP, debugging, refactoring)
- **Debugging**: Xdebug + PHPStorm of VS Code
- **CLI**: Gebruik `php -S localhost:8000` voor snelle lokale server
- **Formatter**: PHP-CS-Fixer of Pint (voor consistente code)

Vergelijkbaar met Delphi:
- Xdebug ≈ `Debug DCUs`
- Composer ≈ `GetIt Package Manager`
- PSR-12 ≈ jouw eigen code conventie

---

### 14. Beveiliging op het web

Drie basisregels:

1. **Nooit vertrouwen op input van de gebruiker**
   - Valideer en saniteer alles.
2. **Gebruik prepared statements** → geen SQL-injectie.
3. **Escape output** → geen XSS.

Extra:
- Gebruik HTTPS
- Stel `Content-Security-Policy` header in
- Vermijd `eval()`, `include($_GET['file'])`, etc.

---

### 15. Snelle referentiegids

| Delphi                         | PHP                              |
|-------------------------------|----------------------------------|
| `IntToStr(x)`                 | `(string)$x` of `strval($x)`     |
| `StrToInt(s)`                 | `(int)$s` of `intval($s)`        |
| `Format('%s heeft %d jaar', [...])` | `sprintf('%s heeft %d jaar', ...)` |
| `Pos('naald', 'hooiberg')`    | `strpos('hooiberg', 'naald')`    |
| `Copy(s, 1, 5)`               | `substr($s, 0, 5)`               |
| `TList<T>`                    | `array` of `SplFixedArray`       |
| `FreeAndNil(obj)`             | `$obj = null;` (PHP heeft GC)    |
| `Application.Terminate`       | `exit;` of `die();`              |

---

## Bijlage A: Voorbeeldproject – Eenvoudige CRUD in PHP

**Doel**: Toon een lijst van gebruikers, en voeg nieuwe toe.

### Bestandsstructuur
```
/public
  index.php
  add.php
/src
  User.php
  Database.php
```

### `/src/Database.php`
```php
<?php
declare(strict_types=1);

class Database {
    private static ?PDO $instance = null;

    public static function getInstance(): PDO {
        if (self::$instance === null) {
            self::$instance = new PDO(
                'sqlite:' . __DIR__ . '/../data/users.db',
                '',
                '',
                [PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION]
            );
            self::$instance->exec('CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, name TEXT)');
        }
        return self::$instance;
    }
}
```

### `/src/User.php`
```php
<?php
declare(strict_types=1);

class User {
    public static function all(): array {
        $stmt = Database::getInstance()->query('SELECT * FROM users');
        return $stmt->fetchAll();
    }

    public static function create(string $name): void {
        $stmt = Database::getInstance()->prepare('INSERT INTO users (name) VALUES (?)');
        $stmt->execute([$name]);
    }
}
```

### `/public/index.php`
```php
<?php
require_once __DIR__ . '/../src/Database.php';
require_once __DIR__ . '/../src/User.php';

$users = User::all();
?>
<!DOCTYPE html>
<html>
<head><title>Gebruikers</title></head>
<body>
  <h1>Gebruikers</h1>
  <ul>
  <?php foreach ($users as $user): ?>
    <li><?= htmlspecialchars($user['name']) ?></li>
  <?php endforeach; ?>
  </ul>
  <a href="add.php">Nieuwe gebruiker</a>
</body>
</html>
```

### `/public/add.php`
```php
<?php
require_once __DIR__ . '/../src/User.php';

if ($_POST['name'] ?? null) {
    User::create($_POST['name']);
    header('Location: index.php');
    exit;
}
?>
<form method="post">
  <input name="name" required>
  <button type="submit">Opslaan</button>
</form>
```

Start met:  
```bash
cd public
php -S localhost:8000
```

→ Bezoek `http://localhost:8000`

---

## Bijlage B: Migratiechecklist

- [ ] Gebruik `declare(strict_types=1);` in elk bestand  
- [ ] Configureer Composer + PSR-4 autoloading  
- [ ] Gebruik PDO met prepared statements  
- [ ] Escape output met `htmlspecialchars()`  
- [ ] Valideer en filter alle input (`filter_var()`)  
- [ ] Gebruik sessies voor state, niet globale variabelen  
- [ ] Test met Xdebug of `var_dump()`  

---

## Slotwoord

Je bent geen beginner — je bent een ervaren ontwikkelaar die een nieuw platform leert. PHP is niet “slecht”; het is **anders**. Met jouw Delphi-discipline kun je er uitstekende, veilige en onderhoudbare webapplicaties mee bouwen.

Succes op je reis van VCL naar views, van `TForm` naar HTTP!

— Einde van het e-book —
```

---

### Wat nu?

1. **Kopieer alles hierboven** naar een `.md`-bestand.
2. **Installeer Typora** (of gebruik VS Code + Markdown PDF).
3. **Exporteer naar PDF** — klaar!

Als je wil, kan ik:
- Een **ZIP-bestand** genereren met alle bestanden (inclusief voorbeeldproject)
- Het e-book omzetten naar **HTML** of **ePub**
- Een **printvriendelijke CSS** toevoegen

Laat het weten!