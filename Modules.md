# Ticket
### Attributes
* user
* text
* date
* status: ('sent', 'ongoing', 'rejected', 'solved')
* priority: ('low', 'medium', 'high')
### CRUD
* (CREATE) Create ticket
* (READ) List tickets
* (UPDATE) Edit ticket
* (DELETE) Delete ticket
### Endpoints
* GET /tickets
* GET /tickets/:id
* POST /tickets
* PATCH /tickets/:id
* DELETE /tickets/:id

***

# Reports
### Attributes
* user
* message
* date
* status: ('sent', 'rejected', 'validated')
### CRUD
* (CREATE) Create report
* (READ) List reports
* (UPDATE) Edit report
* (DELETE) Delete report
### Endpoints
* GET /reports
* GET /reports/:id
* POST /reports
* PATCH /reports/:id
* DELETE /reports/:id