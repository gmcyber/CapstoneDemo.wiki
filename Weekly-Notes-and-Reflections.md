# Week of 17 June
This week I deployed a proof of concept "Hello World" to an ec2 instance.  I used LetsEncrypt certificates and created a systemd configuration for the go application.  Some things that came up.

Go itself is running as root, via the systemd application.  I need to figure out a way to run it at reduced privileges.

In the case of the hello world application, I wrote the whole thing via text editor on the server.  I need to define the development chain such that I write the code on a development box and only the application is shipped to ec2.