El microservicio de **Soporte** es el responsable de gestionar todas las peticiones de ayuda de los usuarios de la aplicación. En concreto, se tramitarán las incidencias producidas y los reportes de mensajes ofensivos. En el caso de las incidencias, el usuario debe rellenar un _Ticket_ explicando el problema encontrado y asignarle una prioridad, posteriormente el técnico será el encargado de modificar el estado de dicha petición. Sin embargo, para denunciar un mensaje ofensivo, el usuario debe rellenar un _Report_ indicando el mensaje y la infracción producida. 

## Módulos
>Endpoint principal:
'/support/v1/'
### Ticket
>#### Attributes
* user
* text
* date
* status: ('sent', 'ongoing', 'rejected', 'solved')
* priority: ('low', 'medium', 'high')
>#### CRUD
* (CREATE) Create ticket
* (READ) List tickets
* (UPDATE) Edit ticket
* (DELETE) Delete ticket
>#### Endpoints
* GET /tickets
* GET /tickets/:id
* POST /tickets
* PATCH /tickets/:id
* DELETE /tickets/:id

***

### Reports
>#### Attributes
* user
* message
* text
* date
* status: ('sent', 'rejected', 'validated')
>#### CRUD
* (CREATE) Create report
* (READ) List reports
* (UPDATE) Edit report
* (DELETE) Delete report
>#### Endpoints
* GET /reports
* GET /reports/:id
* POST /reports
* PATCH /reports/:id
* DELETE /reports/:id


## Integración con APIs internas
**Soporte** se conecta directamente con las APIs de mensajería y usuarios. La ocasión en las que se ejecuta la integración es la siguiente:
* Un _Report_ es aceptado por un técnico como ofensivo, se elimina el mensaje y se actualiza el usuario aumentando el número de mensajes eliminados:
  * (Messages) DELETE messages 
  * (Users) PATCH users


## Integración con API externa
**Soporte** está asociada con una API de envío de correos, SendGrid. Esta se emplea para enviar correos electrónicos a los usuarios a los que le han aceptado un _Report_, en el que se le informa sobre la eliminación del mensaje. 