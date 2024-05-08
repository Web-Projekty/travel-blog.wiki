## Importované třídy

-   [Database](https://github.com/Web-Projekty/travel-blog/wiki/Database)

## Veřejné proměnné

-   int $articlePerPage - počet článků na stránku
-   int $pagesPerList - počet stránek na seznam odkazů (nepočítaje aktuální)
-   boolean foundResults - status vyhledávání
- int counter - počet článků načtených z databáze

## Metody

### `getArticleList()`

-   requires
    -   int $page - stránka na které se uživate právě nachází
    -   string $type - datové pole podle kterého se právě vyhledává
    -   string $orderBy - vyžadované seřazení v jazyce SQL
    -   string $search - vyhledávaný klíč
-   uses
    -   [Database](https://github.com/Web-Projekty/travel-blog/wiki/Database)
-   returns
    -   array of arrays \[ \[
        -   string title,
        -   string date,
        -   string destination,
        -   string id,
        -   string author,
        -   string img(relativní cesta k obrázku)\] \]
    -   pokud nenajde žádné výsledky \[ \[null, null, null, null\] \]

### `typeInput()`

-   returns the type from $\_GET

### `filterInput()`

-   returns the filter from $\_GET

### `searchInput() `

-   returns the search from $\_GET

### `getPages()`

-   uses
    -   public int $counter - počet článků načtených z databáze
        -   potřeba nejprve spustit `getArticleList()`
-   returns
    -   array of array \[ \[
        -   int iterator - number of the page
        -   string url - link of the corresponding page number \] \]
    -   pokud nenajde žádné výsledky \[ \[null, null\] \]
