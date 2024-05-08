## Importované třídy

-   [Database](https://github.com/Web-Projekty/travel-blog/wiki/Database)

## Veřejné proměnné

-   int $articlePerPage - počet článků na stránku
-   int $pagesPerList - počet stránek na seznam odkazů (nepočítaje aktuální)
-   boolean foundResults - status vyhledávání

## Metody

### `getArticleList()`

-   requires
    -   int $page - stránka na které se uživate právě nachází
    -   string $type - datové pole podle kterého se právě vyhledává
    -   string $orderBy - vyžadované seřazení v jazyce SQL
    -   string $search - vyhledávaný klíč
-   uses
    -   [Database](https://github.com/Web-Projekty/travel-blog/wiki/Database)
-   ## returns
-   array of arrays \[ \['title','date','destination','id'\] \] | pokud nenajde žádné výsledky \[ \[null,
    null, null, null\] \]
