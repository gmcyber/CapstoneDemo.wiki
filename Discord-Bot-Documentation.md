# Discord
Discord allows one to create an API application.  This application includes
* name: covid gym
* client id and secret, the id is used later to register a bot
* The application also has an associated Bot, which is a type of Discord user
  * To login, the Bot has a Token which is of security significance and should not be shared.  A secure way to deal with this token needs to be considered when deploying the application.
  * The bot can be public or private, in this case I'm making the Bot private which means that I as owner am the only one authorized to add it to a discord server under my control.
  * A bot also has permissions on what it can and cannot do in the environment.

# Bot Operation
The following code, prompts the user to enter their token.  In a server environment this would need to be in a secured configuration file
![image](https://user-images.githubusercontent.com/37155987/85461776-bf622180-b572-11ea-8d06-a3d0cf408131.png)
A Discord member who has access to the covidgym channel types a message and this results in a callback to the python application.

# The Code
* [covid-gym.py](https://github.com/gmcyber/CapstoneDemo/blob/master/discord/covid-gym.py)

