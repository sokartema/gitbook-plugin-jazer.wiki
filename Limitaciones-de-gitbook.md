Cuando creo un gitbook en un subdirectorio de un proyecto e intento desplegarlo (por ejemplo en `gh-pages`) no logro que funcione. No está claro que se pueda como se indica en esta cita:

**gitbook is not meant to be used for building into a subdirectory**

tomada de [issues/68](https://github.com/GitbookIO/gitbook/issues/688).

En este issue se habla de añadir una opción `root`en `book.json`pero no se si está implantado:

*You can easily add an option root to use a subdirectory, example:*

```
{
    "root": "./docs",
}
```