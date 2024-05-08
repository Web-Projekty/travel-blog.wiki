## Importované třídy
* [databaseClasses](https://github.com/Web-Projekty/travel-blog/wiki/databaseClasses)
## Veřejné proměnné
## Metody
* `getTittleArray()`
  * returns array - všechny titulky článků v databázi
* `getArticleById()`
  * requires int $articleId - id článku ke kterému vypíše podrobnosti
  * returns associative array:
    * boolean ['succesfull'] - status provedení operace
    * 