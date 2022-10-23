# Autenticación básica 

* Mecanismo más elemental de autenticación a través de HTTP. 
* Definido en el RFC 1945 y RFC 2617 
* No es elegante, pero cumple su función. 
* Es simple, pero poco fiable. 
* No obliga al uso de cookies ni de formularios de acceso. 

# JWT

* Json Web Token. 
* Realmente no es un estándar de autenticación. 
* Se trata de un estándar para la creación de tokens de acceso que permiten propagar la identidad y privilegios.
* La información puede ser verificada y confiable, porque está firmada digitalmente. 
* No obliga a que el servidor maneje la sesión. 

# OAuth 2.0

* Estándar abierto para la autorización de APIs.
* Permite compartir información entre sitios sin compartir de la identidad.
* Mecanismo utilizado por grandes compañías, como Google, Facebook, Microsoft, Twitter y Github.
* Implementa diferentes flujos de autenticación: authorization code flow, resource owner password credential flow, implicit flow, ... 
* Se definen varios roles (Dueño del recurso, Cliente, Servidor de recursos protegidos Y Servidor de autorización)