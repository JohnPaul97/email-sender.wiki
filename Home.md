Email-sender is a system used for sending emails through TCP protocol. The system is composed of three microservices: server or the main server (NodeJs app which exposes API for the client, generate auth token at login and validate it for the requests sent to the secured endpoint, communicate with a remote mongo database to check for user existence, create clients for email server when user requests to send an email), email-server (nodeJs standalone server which listens to a TCP port for requests, and when a client connects, it will send an email via SMTP protocol using a given payload) and front (which is a ReactJS simple web client for the server that consumes API from server and gives the user possibility to login and send emails via its interface).

C4 diagram:

