Discord allows one to create an API application.  This application includes
* name: covid gym
* client id and secret, the id is used later to register a bot
* The application also has an associated Bot, which is a type of Discord user
  * To login, the Bot has a Token which is of security significance and should not be shared.  A secure way to deal with this token needs to be considered when deploying the application.
  * The bot can be public or private, in this case I'm making the Bot private which means that I as owner am the only one authorized to add it to a discord server under my control.
  * A bot also has permissions on what it can and cannot do in the environment.