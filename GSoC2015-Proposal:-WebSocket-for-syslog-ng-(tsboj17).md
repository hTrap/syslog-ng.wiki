## Introduction
Syslog-ng is one of the most famous logging daemon. It can receive log messages from a lot of sources (file, tcp/udp, zmq) and can send logs to lots of destinations (amqp, sql, tcp). It works on lots of platforms.
The WebSocket is a wordwide full-duplex tcp-based protocol and it has been designed to be implemented in web browsers and web servers, but it can be used by any client or server application.
It would be great if Syslog-ng could send and receive log messages through WebSocket.

## Benefit to community
With Syslog-ng including WebSocket, it would have one more source and destination pair and be more attractive which would cause more people and organizations to use it. Nowadays the WebSocket is very worldwide, for example a lot of browser game is based on it so it has a big future and if Syslog-ng could receive logs from this protocol that would open up more opportunities. Also the API is being standardized in Web IDL by W3C.

## The WebSocket
No other solution exists that provides true bidirectional communication like WebSockets, there is a persistent connection between the client and the server and both parties can start sending data at any time.
It's built on TCP, message based communication which uses HTTP in application layer. Because of this, it's very simple to use and understand.

The communications go through port 80 which is the port of HTTP. This is one of the best
benefit because this port is common. That means the sysadmins don't have to open any port on
firewall because the port 80 is usually opened.

## Useful use-cases
* The logging is very important in the sysadmins' work. But what if the user wants to know about some kind of log messages like wrong authentication? With WebSocket supporting it it would send these kind of messages to the custom HTML page. Here the logs can be checked
* The Syslog-ng can receive logs from applications which are using WebSocket
* It can be a mobile monitoring solution too. Syslog-ng sends logs through WebSocket and the mobile app receives through it

Summarized: The IoT is more and more widely known which means every device we use goes to the internet and they can be configured from that. How can we check these devices? They can communicate on a lot of protocols (http, xmpp, mqtt etc.). One of them is WebSocket. Because of this, the proposal can be useful for checking different devices after this project because the Syslog-ng can receive and send log messages on it.

If this project is successful, the secure WebSocket could be implemented with minimal effort,
also it uses TLS for secure connections.




## The advantages of the project for me
I use Syslog-ng almost every day, but right now I don't know how it works, I see it as a black box. After the project I minimally could know how the code works. 
Needless to say, I would:
* enrich my development skills deeper (coding and tests in C mostly)
* know more about HTTP protocol
* learn new technologies (WebSocket)

These experiences are useful for the future because I want to be a DevOps engineer. 

## Aims
I want to implement the WebSocket as simple source and destination like tcp/udp, file etc.

## Implementation
For the sake of the cause I would like to use the libwebsockets library which is a lightweight pure C library built to use minimal CPU and memory resources, and provide fast throughput in both directions.
I think the developers have to write tests, especially unit tests. With those, the functions can be tested and the problems are avoidable. The functional tests are requisites too because the work can be proved.

## Timeline
* Apr 28th – May 23th
	* Getting deeper knowledge of WebSocket and Syslog-ng source and destination
	* Getting familiar with Syslog-ng code base
* May 23th – Jun 23th
	* Designing the structure of new source
  	* Implementing WebSocket source to Syslog-ng
	* Writing unit tests and end-to-end tests
* Jun 24th – Jul 26th
	* Designing the structure of new destination
	* Implementing WebSocket destination to Syslog-ng
	* Writing unit tests and end-to-end tests
* Jul 26th – Aug 5th
	* Measuring the code: code coverage, leak hunting, etc.
* Aug 6th – Aug 17th
	* Finalizing the code
	* Review and code cleanup → The code has to fit to the rules of clean code (of course not so strictly)
	* Performance measuring

I don't expect any longer period away from keyboard. Now I do not have any vacation or traveling plan. I am working part-time so I have to work 3 days (24 hours) in a week but the rest of the time I can work on my project.

## About me
I am a Computer Engineering student at Budapest University of Technology and Economics. I expect to graduate in 2016. I have been using Linux since 2010. I am a system administrator in Schönherz dormitory. I mostly use Ubuntu (and forks of it) on my desktop machine, but on servers I use Debian. 
I have experience programming in C, C++, Python. Besides of these, I used Java, PHP, C# but these were only for homeworks. My favorites are the former ones. The Test Driven Development is not far away from me either. I have developed a bigger python project in TDD for 4 months. It was meant to be an open-source project but it failed so the code didn't get to GitHub.


Because of my system administrator title, I am familiar with Syslog-ng configuration. I know the syntax, the usage and how to debug. I like to learn new things, should it be protocol, programming language, code base, does not matter. I am an enthusiastic guy who always does his job conscientiously.


Last but not least I want to express my gratitude to László Mészáros and Ádám Mózes for sharing their helpful thoughts about this project with me.

## References

* https://github.com/balabit/syslog-ng
* http://en.wikipedia.org/wiki/WebSocket
* https://libwebsockets.org/trac/libwebsockets
* http://lucumr.pocoo.org/2012/9/24/websockets-101/
* http://www.codepool.biz/tech-frontier/libwebsockets-introduction.html