## Connection of Syslog-NG and ZeroMQ:

Today syslog-ng is the de facto logging standard used on a lot of diferent platforms and knows a lot of destinations. However it is compiled to a lot of platforms it is also fast and reliable.

ZeroMQ is a very popular, "more practical" socket implementation (some usage example: ). MQ means message queue but in fact it is a more practical useage of sockets. It hides a lot of overhead from developers. (For example auto-reconnect) and give possiblities to use a lot of message patterns (pub-sub, req-rep, push-pull, router-dealer)

It would be good if syslog-ng could send and receive logs from/to zmq destination/source and could use it in inner communication.

## Benefits:

People could easier debug one of the very popular config management tool called Salt, debug theirs inner tools that uses zmq, send data to LogStash via this protocol or monitoring theirs infrastructure.

The other benefit of that project is the performance if syslog-ng could use zmq in their transport layer. Syslog-ng uses logproto and logtransport in its internal works. These has a lot of overhead because of the nature of a socket that can be replecable with a zmq interprocess socket, it has a lot of advantages (speed, performance overhead, mantenability (thanks due to less complexity), easier understanding of internal works)

Zmq evolve from day to day there are new features that come into their code base (e.g.: authentication and encryption) not part of gsoc but later I would like to use in syslog-ng (for example encrypted connection between two syslog-ng via zmq socket)


## Aims:

There are 2 different aim that I would like to reach with that.

Implement zmq source and destination.

Implement zmq transport

## Implementation:

To reach the aims I would like to use libzmq which is written in C and can be used easily with syslog-ng code  base.

I think implementation contains testing too. I would like to write functional tests which proove the work of destination and source and write unit test to show if the function one by one work fine.


## Timeline:

* 2-3 weeks gain more knowledge about syslog-ng inner codebase

* 2 (3) weeks to implement zmq source

* 2 (3) weeks to implement zmq destination

* 4 (5) weeks to implement the transport layer

* 2 weeks review and code cleanup

(original time(time with some buffer)) (These times contain some buffer if any unexpected happen)

***

## About me:

I am a student at Széchenyi István University, learning software engineering. I began to use linux from 2008 at home and at work. I have experience in programming c, python, php. I know syslog-ng from 2008. I like its config syntax, its usage and how to debug it. I started to get to know its code base from last year, read its mailing list. I still didn't contribute on any open source project, but one of my aim to do it and I think it is a good initial point. And I like the community which is around both zmq and syslog-ng.