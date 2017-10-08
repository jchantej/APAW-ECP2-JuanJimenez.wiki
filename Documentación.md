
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

Entrada | Respuesta | Excepciones
-- | -- | --
authorName: String | CREATED| BAD_REQUEST(400)
Nombre del author| (201) | {"error"="AuthorFieldInvalidException"} 


***
## Obtener un Autor GET /authors/{id}
>Permite obtener un autor segun su id  
Ejemplo: GET `/authors/7`  

Entrada | Respuesta | Excepciones
-- | -- | --
 -- | OK (200) {"id":3,"name":"Pablo Jimenz","languaje":"Español"} | BAD_REQUEST(400)  {"error"="AuthorIdNotFoundException"}   {"error":"RequestInvalidException"}

***
## Lista Autores GET /authors
>Permite obtener una lista de autores
Ejemplo: GET`/authors`  

Entrada | Respuesta 
-- | -- 
 -- | OK (200) [{"authorName":"Pablo Jimenez","authorLanguaje":"Español"},{"authorName":"Juan Jimenez","authorLanguaje":"Español"}]

***
## Crear un Book POST /books
>Permite crear un libro y asociarlo a un autor

Ejemplo: POST /books {1:123:Programacion}  

Entrada | Respuesta | Excepciones authorId = No Existe isbnBook = Debe ser Entero
-- | -- | --
authorId: id Author isbnBook: int isbn titleBook: String nombre del libro | CREATED (201) | BAD_REQUEST(400) {"error":"RequestInvalidException"} {"error"="AuthorIdNotFoundException"} {"error"="AuthorFieldInvalidException"} 