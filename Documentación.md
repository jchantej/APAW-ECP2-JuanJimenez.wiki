
***

## Introducción
>Gestión de libros

***

## Entities
En la siguiente imagen se muestra el diagrama de clases:  
![](https://github.com/jchantej/APAW-ECP2-JuanJimenez/blob/master/docs/ECP-book-author.png?raw=true)

# API REST

## Crear un Autor POST /authors
>Permite crear un autor

Ejemplo: POST /authors {Pablo Jimenez}  

Entrada | Respuesta | Respuesta Vacia
-- | -- | --
authorName: String | CREATED| BAD_REQUEST(400)
Nombre del tema | (201) | {"error"="AuthorFieldInvalidException"}


***
## Obtener un Autor GET /authors/{id}
>Permite obtener un autor segun su id  
Ejemplo: POST `/authors/7`  

Entrada | Respuesta | Excepciones
-- | -- | --
 -- | OK (200) {"id":3,"name":"Pablo Jimenz","languaje":"Español"} | BAD_REQUEST(400)  
{"error"="AuthorIdNotFoundException"}   {"error":"RequestInvalidException"}




