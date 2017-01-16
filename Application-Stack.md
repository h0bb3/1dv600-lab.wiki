Because of the complexity inherited in creating software this early in the education, you will be handed a web application with a fully functional front end (client) and a partially implemented back end (server). This application stack is implemented in a modern way and the two modules (the client and the server) will communicate via HTTP requests specified in
a RESTful specification that will be given to you.

The application is a book library where you are going to Create, Read, Update and Delete (CRUD) a book. The front end is implemented using a Single Page Application (SPA) architecture, which means that no rendering is done on server side ­­all logic for the visual part is done locally and no reload of the page is needed. This also means that the border
between back end and front end is very sharp, the only way to know how to communicate is to use the API.

The application server is executed in a virtual machine that is managed via Vagrant, the client is executed in your web browser.