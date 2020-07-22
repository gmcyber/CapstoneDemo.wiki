> :bulb: This is a running narrative filled out at least weekly that captures your reflections and any notable events in your capstone since the last report.  The purpose of this section is to provide a chronological record of your progress as opposed to discrete topic related notes.

# Week of 8 June
This week I deployed a proof of concept "Hello World" to an ec2 instance.  I used LetsEncrypt certificates and created a systemd configuration for the go application.  Some things that came up.

Go itself is running as root, via the systemd application.  I need to figure out a way to run it at reduced privileges.

In the case of the hello world application, I wrote the whole thing via text editor on the server.  I need to define the development chain such that I write the code on a development box and only the application is shipped to ec2.

# Week of 15 June
Finished up the relevant chapters of Yellavula, allowing me to model a very Simple Rest application with an entity called Card.  A card is made up of a unique id, a name (like pushup) and description.  I was able to implement GET (list), POST(create) and DELETE(delete) methods.

I created a [Project 1 video demonstration](https://drive.google.com/open?id=1sMUbH4bV8ZkIfmuh5sOYlWL8YHTGddz9) to close out the Project 1 milestone.

I've decided to continue on with the current topic for Project 2, feeling relatively confident and my progress to date.

# Week of 22 June
This week I spent a good deal of time researching and implementing a proof of concept discord bot and bot client.  This involved creating a developer account and application on discord and then integrating that account information with a local python application that is able to respond to events taking place in the discord workspace.  Although the initial application is in Python, I anticipate no issues converting the application to GoLang and hosting within the same production environment developed during Project 1.  I was favorably impressed by the authentication and authorization controls that Discord demands of a Bot.
* [[Discord Bot Documentation]]

Additionally, I was able to figure out how to run my go-web ("Hello World") application as a limited user on the covid-gym.com server.
* [[systemd configuration for Go Application]].
# Week of 29 June
This week I spent some time in defining the Entities that will likely make up the application.  I used Lucid Charts to make this happen.  The diagram is database agnostic and may be implemented with a NoSQL/JSON format in lieu of a relational database.  The link to the diagram can be found [here](https://github.com/gmcyber/CapstoneDemo/wiki/Entity-Relationship-Diagram) 

# Week of 6 July
* This week I wrapped up Project 2 by integrating an existing Go Based Bot called [pingpong](https://github.com/bwmarrin/discordgo/tree/master/examples/pingpong) with the Bot account I created last week.  This particular Bot has more logic the python one tested last week in that it retrieves channel text and responds to the channel if it reads "ping".
* I created a [demonstration](https://drive.google.com/file/d/1x2brlpRv5zxhc3uEAJ3Q1HFxsFsrvFlU/view?usp=sharing) that highlighted the completion of all the issues within the [Project 2 Complete Milestone](https://github.com/gmcyber/CapstoneDemo/milestone/9).
* I've begun documenting any known [[ global and ethical concerns]].
* I'm now sure that I'd like to pursue Project 1 as the basis for my Capstone Proposal and will begin work on the Design Proposal as well as the Contextual research expected in a Capstone Project.

# Week of 13 July
* Exploring two more ethical concerns related to Privacy
  *  The imperative to only store that data that is required for application functionality as opposed to market research that targets the user
  *  Privacy concerns related to storing user credentials and other PII.