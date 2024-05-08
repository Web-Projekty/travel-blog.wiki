## Importované třídy

-   [Database](https://github.com/Web-Projekty/travel-blog/wiki/Database)

## Veřejné proměnné

## Metody

### `getTittleArray()`

-   returns array - všechny titulky článků v databázi

### `getArticleById()`

-   requires int $articleId - id článku ke kterému vypíše podrobnosti
-   returns associative array:
    -   **Error handeling**
    -   boolean ['succesfull'] - status provedení operace
    -   string ['errorMsg'] - dodatečné informace k selhání
    -   **Detaily článku**
    -   string ['title'] - název článku
    -   string ['content'] - obsah článku
    -   string ['img'] - relativní cesta k obrázku pro článek
    -   string ['author'] - název autora
    -   string ['destination'] - název destinace
    -   string ['date'] - datum vydání

### `countRows()`

-   requires int $database - číslo vybrané tabulky v databázi
    -   1 - Articles
    -   2 - Destinations
    -   3 - Users
-   uses
    -   [Database](https://github.com/Web-Projekty/travel-blog/wiki/Database)
-   returns boolean error | int počet řádků

### `getLastId()`

-   requires int $database - číslo vybrané tabulky v databázi
    -   1 - Articles
    -   2 - Destinations
    -   3 - Users
-   uses
    -   [Database](https://github.com/Web-Projekty/travel-blog/wiki/Database)
-   returns int poslední id v databázi

### `getIdArray()`

-   requires int $database - číslo vybrané tabulky v databázi
    -   1 - Articles
    -   2 - Destinations
    -   3 - Users
-   uses
    -   [Database](https://github.com/Web-Projekty/travel-blog/wiki/Database)
-   returns int array - všechny id v databázi
