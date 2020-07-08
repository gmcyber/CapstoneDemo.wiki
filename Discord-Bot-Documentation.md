# Discord

Discord allows one to create an API application.  This application includes
* name: covid gym
* client id and secret, the id is used later to register a bot
* The application also has an associated Bot, which is a type of Discord user
  * To login, the Bot has a Token which is of security significance and should not be shared.  A secure way to deal with this token needs to be considered when deploying the application.
  * The bot can be public or private, in this case I'm making the Bot private which means that I as owner am the only one authorized to add it to a discord server under my control.
  * A bot also has permissions on what it can and cannot do in the environment.

# References Used
  * https://realpython.com/how-to-make-a-discord-bot-python/
  * http://bwmarrin.github.io/discordgo/

# Bot Operation
The following code, prompts the user to enter their token.  In a server environment this would need to be in a secured configuration file
![image](https://user-images.githubusercontent.com/37155987/85461776-bf622180-b572-11ea-8d06-a3d0cf408131.png)
A Discord member who has access to the covidgym channel types a message and this results in a callback to the python application.

# Python Dependencies
* Python3 should be installed already
## Pip3 and packages
```bash
sudo apt-get install python3-pip
sudo pip3 install discord.py
```
# The Python Code
The discord module does a great job abstracting the discord API from the user.  I added the getpass module in order to hide the secret token and prevent it from being inadvertently included in my open github repo.
There are two asynchronous functions that monitor login as well as any message traffic to the covidgym channel
* [covid-gym.py](https://github.com/gmcyber/CapstoneDemo/blob/master/discord/covid-gym.py)

# Write this in GO and communicate with covid-gym.com