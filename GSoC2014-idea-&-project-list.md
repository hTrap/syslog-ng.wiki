This is the idea list page, the [main page][wiki-main] contains general information about the Google Summer of Code program and syslog-ng.

 [wiki-main]: https://github.com/balabit/syslog-ng/wiki/GSoC2014

Table of contents
=================

* [XMPP destination](#sng-xmpp)
* [Config visualisation](#sng-confvis)
* [0MQ transport](#sng-zmq)

 [gh:talien]: https://github.com/talien
 [gh:algernon]: https://github.com/algernon
 [sng-ose-list]: https://lists.balabit.hu/mailman/listinfo/syslog-ng

------------------------------------------------------------------------

<a name="sng-xmpp"> XMPP destination for syslog-ng </a>
------------------------------------------------------

The goal of this project is to deliver an XMPP destination, which can push log messages to an XMPP server as XMPP messages. Either simple messsage push, with configurable node, jid, password, and destination jid, or publish/subscribe model should be supported.

**Proposed by**: [Viktor Tusa][gh:talien]

**Mentor**: [Viktor Tusa][gh:talien] (co-mentor [Gergely Nagy][gh:algernon])

**Student**:

**Deliverables of the project**:
 * A simple XMPP destination, able to communicate with an XMPP server, and deliver messages.
 * Simple message push model, or publish subscribe model.
 * Code flexible enough to support the other model later, or at worst, code that is easy enough to adapt and improve upon

**Desirable skills**:
 * Familiarity with syslog-ng on at least a strong user level
 * Stable knowledge of XML
 * Familiarity with at least one IM protocols.
 * Familiarity with the C language (deep knowledge not required, but C coding experience is strongly recommended)
 * Prior knowledge of the syslog-ng code base is recommended, but not required

**What the student will learn**:
 * Working with an existing, well-established software project
 * Simple, but efficient multi-threaded programming in C
 * XMPP protocol knowledge, and Instant Messaging systems model.
 * Basic Bison & Flex skills, an intro into writing parsers and grammars

**Communication & Code repository**: The [syslog-ng OSE mailing list][sng-ose-list] will be used for communication, and GitHub for code hosting.

<a name="sng-confvis">Configuration visualisation</a>
-----------------------------------------------------

Creating a complicated configuration for syslog-ng, especially one that spans multiple files and uses advanced features like blocks or junctions is no small task. Debugging them is even harder. The goal of this project would be to write a tool (of some sort) that gives one an overview of syslog-ng's config, a visual graph of how the different pieces are connected.

This tool would be in part embedded in syslog-ng, and would work on the instantiated structures it internally has, and a tool outside of it, that would do the actual display.

**Proposed by**: [Viktor Tusa][gh:talien]

**Mentor**: [Viktor Tusa][gh:talien] (co-mentor [Gergely Nagy][gh:algernon])

**Student**:

**Deliverables of the project**:
 * Support added to syslog-ng that can observe the configuration in use
 * ...that can output enough information about it that allows displaying a graph visualizing it
 * An external tool that turns the raw information into something visible

**Desirable skills**:
 * Familiarity with syslog-ng on at least a strong user level
 * Familiarity with the C language (deep knowledge not required, but C coding experience is strongly recommended)
 * Familiarity with (or willingness to learn) data structures in C and Glib (trees, hash maps, arrays, etc)
 * Fundamental skill in graph theory, and theory of graph drawing
 * Prior knowledge of the syslog-ng code base is recommended, but not required

**What the student will learn**:
 * Working with an existing, well-established software project
 * How complex configuration is read and stored in syslog-ng
 * How to graphically display the complex internal state of an application

**Communication & Code repository**: The [syslog-ng OSE mailing list][sng-ose-list] will be used for communication, and GitHub for code hosting.

<a name="sng-zmq">ZMQ transport</a>
-----------------------------------------------------

0MQ is a high-performance messaging library, which can provide an easy interface to in-process, inter-process and inter-node communication. It can transport any type of payload in a fast and reliable way, without the need of a message broker.

Using 0MQ as a transport layer in syslog-ng can provide us a flexible way to use several messaging models (publish-subscribe, push-pull, etc.) for distributing logs and events.

**Proposed by**: [Viktor Tusa][gh:talien]

**Mentor**: [Viktor Tusa][gh:talien] (co-mentor [Gergely Nagy][gh:algernon])

**Student**:

**Deliverables of the project**:
 * A full 0MQ transport implementation for client and server side.
 * A working model for a specified messaging pattern.

**Desirable skills**:
 * Familiarity with syslog-ng on at least a strong user level
 * Familiarity with message queuing (publish/subscribe model, MQ systems).
 * Familiarity with networking and the socket interface.
 * Familiarity with the C language (deep knowledge not required, but C coding experience is strongly recommended)
 * Prior knowledge of the syslog-ng code base is recommended, but not required

**What the student will learn**:
 * Working with an existing, well-established software project
 * Simple, but efficient multi-threaded programming in C
 * Deeper knowledge of message queueing models and systems.
 * Basic Bison & Flex skills, an intro into writing parsers and grammars

**Communication & Code repository**: The [syslog-ng OSE mailing list][sng-ose-list] will be used for communication, and GitHub for code hosting.