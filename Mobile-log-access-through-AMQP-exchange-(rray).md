## Mobile log access

syslog-ng now has built-in support to send messages to an AMQP server, but there
are few tools out there that make heavy use of this feature.
This project aims to set up an AMQP exchange capable of receiving logs from a
syslog-ng instance and then broadcasting them to a set of dynamic subscribers.
The main focus of this project will be to implement the AMQP exchange, and a
client android app for subscribing to the messages.


## Benefits

The project carries with it the inherent benefit of enabling users to read logs
on the go. This can be essential for when one only has access to mobile phones,
   since there is no good interface for reading logs from specific servers on
   mobiles yet.

Another benefit of this project is the creation of a basic template for
configuring an AMQP server and its communication with the syslog-ng instance and
the client apps, which will make development of client apps for other platforms
like personal computers or even webapps much easier.

Overall, a major focus of the project will be the convenience it brings to the
users and developers alike who wish to implement remote-viewing of logs.


## Aims:

Configure an AMQP server and set it up to store logs published by the syslog-ng
instance and broadcast them to subscribers.

Make an android client app for reading the logs from the AMQP server. These will
act as the subscribers to the AMQP exchange.


## Implementation:

The plan right now is to use RabbitMQ for setting up the AMQP exchange and
making the app android app using the standard android development kit.
The android app will have features to distinguish logs based on priority levels
and other criteria like word filters.


## Timeline:

2-3 to absorb the syslog-ng codebase and get a good grasp of how it interacts
with an AMQP server.

2-3 weeks to get the server to work ( without authorization support )

2 weeks to implement encryption and authorization support for the AMQP server.

3 weeks to create the android app and get it to handle ssl connections to the
AMQP exchange.

2 weeks spent reviewing/testing/cleaning the code.


## About me:

I'm a CS major at University of California, San Diego. I've been using and
following linux since 2012, and have been programming since 2011. I have
the most experience in programming in C++ and C, but I picked up Java over the
past few months and am now fairly efficient at it. I also have experience using
PHP and Python. I was first exposed to syslog-ng when I set it up on a FreeBSD
machine that I was administrating. As for the syslog-ng codebase, apart from the
time spent reviewing the code while applying for the GSoC candidature, this
summer will be my first full exposure to it. 
My first encounter with remote logging was at the Intuit Hackathon at my
university where I wrote a vanilla tls-encrypted daemon/client pair to allow
users to read logs on their local machines. This project had severe limitations
in that it wasn't efficient and wasn't user-friendly. With this proposal,
I aim to fulfill all the short-comings of my earlier project and explore
in-depth the possibilities of remote log-viewing that I thought of at that
hackathon.
