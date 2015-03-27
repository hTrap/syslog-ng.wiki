# syslog-ng for Python

## Introduction
Syslog-ng is a cross platform log management solution to collect, filter, classify store and forward log messages. This application is able to collect logs from various sources and then send them to various destinations. It is a reliable, scalable solution for centralized logging, which can be used with TLS encryption.

## Goal
Main building blocks of syslog-ng message processing pipeline:
* sources
* parsers
* filters
* rewrite rules
* template functions
* destinations

If you would like to use syslog-ng with a unique system or you need to use it in an unusual way, you have to implement your solution in C programming language. Coding in C is a little hard and slow, so if you do not have much time or the proper knowledge you may not be able to integrate this software to your system.

Supporting Python will be very useful, because it is a popular, easy to use scripting language. If you do not know Python you can learn it very quickly. Donald Knuth said in 2012: “It was nice to learn Python; a nice afternoon”. Python is very expressive, which means that we can usually write much fewer lines of Python code than would be required for an equivalent application written in C or C++. The core philosophy of this language focuses on simplicity and readability. If we can express our thoughts in a simpler way, why should we complicate it? Python supports multiple paradigms, such as imperative, object-oriented or procedural styles. It uses automatic memory management, dynamic types and has a large standard library. There is a whole bunch of Python interpreters, implemented for various systems. If standard library is not enough, you can easily install third-party libraries with pip or easy_install package managers.

The goal of this project is to make it possible to implement elements of the message processing pipeline in Python. There is a Python destination plugin in syslog-ng-incubator (it is the place, where you can find experimental tools and modules for syslog-ng), but it is only 1 from the 6 pipeline components, which is a good start.


## Timeline
* May
 * Preparing the development workspace
 * Getting familiar with syslog-ng source code
 * Analysing syslog-ng Python destination plugin
 * Learning a lot about Python and C integration
* June
 * I would like to start developing with the source plugin
 * I will test my code with unit tests
 * When source plugin is done, I am going to create as many pipeline elements as I can
* August
 * Creating functional and End-to-End tests
 * Writing documentation and example codes
 * Code cleanup

## About me
I am a fifth-year Information Technology Engineering student at Budapest University of Technology and Economics. My favorite languages are C, Java and Python. I was a network co-administrator at Schönherz Zoltán dormitory for a year. This network has almost 1300 endpoints, so handling it was a big challenge for me. I have further developer knowledge, because I have been working as a software developer intern since last summer. I am familiar with TDD because I use it at my workplace. This job is part-time job, so I can spend enough time on this GSoC project.

## References
* https://github.com/balabit/syslog-ng
* https://www.balabit.com/network-security/syslog-ng/opensource-logging-system
* https://en.wikipedia.org/wiki/Syslog-ng
* https://en.wikipedia.org/wiki/Python_%28programming_language%29