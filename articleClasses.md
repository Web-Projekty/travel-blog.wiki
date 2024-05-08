## Importované třídy
* [databaseClasses](https://github.com/Web-Projekty/travel-blog/wiki/databaseClasses)
## Veřejné proměnné
## Metody
* `getTittleArray()`
  * returns array - všechny titulky článků v databázi
* `getArticleById()`
  * requires int $articleId - id článku ke kterému vypíše podrobnosti
  * returns associative array:
    * **Error handeling**
    * boolean ['succesfull'] - status provedení operace
    * string ['errorMsg'] - dodatečné informace k selhání
    * **Detaily článku**
    * string ['title'] - název článku
    * string ['content'] - obsah článku
    * string ['img'] - relativní cesta k obrázku pro článek
    * string ['author'] - název autora
    * string ['destination'] - název destinace
    * string ['date'] - datum vydání
* ```python
countRows()
```