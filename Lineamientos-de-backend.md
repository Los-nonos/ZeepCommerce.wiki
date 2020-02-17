# Base
* Implementaciones concretas a menos que sean librerías
* Nombres identificativos

## Actions
Contienen el manejo de información entre el adapter, el handler, presenter y devuelve la respuesta

## Adapters
Contienen toda la información para devolver el command que entiende el handler y lanzar excepciones en caso de que haya errores de cliente

## Handlers
Contiene la lógica del caso de uso

## Presenter
Es el encargado de limpiar la información que se entrega al cliente, esta clase implementa una interfaz guardada en /API/Http/Presenter/Base/

## Repositorio
Contiene toda la información y lógica de guardado y recuperación de datos de la base de datos, esta clase implementa una interfaz situada en /Domain/Interfaces/

## Service
Contiene toda la lógica que limpia y parsea los datos o a su vez alguna lógica al cual define una regla de dominio, como puede ser un VerificateUniqueUserEmail(email)

# Actions
Debe corresponder los siguientes checks:
* Contener todos los tipos
* Devolver bien los códigos de estado:
  * Creado algo: 201 Created
  * Editado algo: 200 OK
  * Destruido algo: 204 NO_CONTENT
# Presenters
* La base debería ser:
`{ result: data }`
 Por ejemplo, en login es `result: { user, token }`, pero en un endpoint con paginación debería ser `result: { items: [], page, itemsCount }`
# Errores
A implementar