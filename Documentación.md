
***

## Introducción
>Gestión de libros

***

## Entities
En la siguiente imagen se muestra el diagrama de clases:  
![](https://github.com/jchantej/APAW-ECP2-JuanJimenez/blob/master/docs/ECP-book-author.png?raw=true)

# API REST

## Crear un Autor POST /author
>Permite crear un autor


Entrada | Respuesta | Respuesta Vacia
-- | -- | --
authorName: String | CREATED| BAD_REQUEST(400)
Nombre del tema | (201) | {"error"="AuthorFieldInvalidException"}



