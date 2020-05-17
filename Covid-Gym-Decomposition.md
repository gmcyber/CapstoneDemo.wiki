![CovidGym](https://github.com/gmcyber/CapstoneDemo/blob/master/topics/covid-gym/map.png)
[MindMap](https://drive.google.com/file/d/162dD5ASFcrC9bEAEi1HaFr2Vm6Gsb4Jo/view?usp=sharing)
> :bulb:  The following outline is markdown export from mindmup, which is a very helpful feature.

# COVID GYM Outline

## Clients

### C++ Console (Linux)

Why C++ and Linux?  I'm teaching a course on Linux Programming so some of the examples I create can be used for class purposes.

### Web Client

A standard browser

### Bot

It would be very interesting to "distract" a truly verbose discord/slacker with a set of hard exercises.  Perhaps there is a threshold of posts that once reached would send the culprit a 60 second set of planks.


This is colored red as it represents an area with a lot of unknowns.

#### Discord

#### Slack

## Server

Cloud based system that exposes services to the client via a secure RESTful interface.

### Authentication

To the extent possible, I want to outsource authentication, this might be service such as OAuth, SAML etc...

#### SSO Client

##### Discord

##### Google

### User

#### Registration

Rather than building an authentication system from scratch, leverage Google, Github, Discord, Facebook as SSO providers.

#### Profiles

Depending on the user, they might only have access to their own body weight.  We'd need to filter proposed exercises based upon their access to say dumbells and pullup bars.

#### Workout History

Sort of a stretch goal, but one could adjust reps, weight and duration based upon past performance.

### Security

#### Data at Rest

Encryption of user data is a must, out source passwords to an SSO provider

#### Data in Transit

HTTPS with max ciphers combined with a CA and possibly client certificates

### Server Side Language

I'm leaning towards using GO and as such it represents a learning curve as I haven't used it before.  I will use the time in design project 1 study and implement simple examples of REST services.

#### API

It makes sense to have an API to access functionality of the application.  There are multiple clients that can all interface with a single API via REST over TLS.

##### REST

#### Database

To capture session data we will need a database.  I will likely use a NoSQL database like Mongo due to the likely possibility of changes in the schema associated with exercises.