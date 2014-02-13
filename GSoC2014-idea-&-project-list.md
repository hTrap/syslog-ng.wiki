Table of contents
=================

* [Guidelines](#guidelines)

* [Proposals](#proposals)

  + [XMPP destination](#sng-xmpp)
  + [Configuration visualisation](#sng-confvis)
  + [0MQ transport](#sng-zmq)
  + [Type hinting from the start](#sng-source-typehint)
  + [Integration to config management systems](#sng-config-management)

 [gh:talien]: https://github.com/talien
 [gh:algernon]: https://github.com/algernon
 [sng-ose-list]: https://lists.balabit.hu/mailman/listinfo/syslog-ng

------------------------------------------------------------------------

<a name="guidelines">Guidelines</a>
===================================

This is the idea list page, the [main page][wiki-main] contains
general information about the Google Summer of Code program and
syslog-ng. During the programme, the
[syslog-ng OSE mailing list][sng-ose-list] will be used for
communication, and students will be asked to host their work on
GitHub, in their own repository (in a fork of either
[syslog-ng][sng:repo] or of the [incubator][sng:repo:incubator],
whichever is appropriate). Code written during GSoC will need to be
under the same license syslog-ng is under: either the GNU General
Publi License (v2+) for modules, or the GNU Lesser General Public
License (v2.1+) for common code.

 [wiki-main]: https://github.com/balabit/syslog-ng/wiki/GSoC2014
 [sng:repo]: https://github.com/balabit/syslog-ng
 [sng:repo:incubator]: https://github.com/balabit/syslog-ng-incubator

<a name="proposals">Proposals</a>
==================================

<a name="sng-xmpp"> XMPP destination for syslog-ng </a>
------------------------------------------------------

The goal of this project is to deliver an XMPP destination, which can
push log messages to an XMPP server as XMPP messages. Either a simple
message push (with configurable node, jid, password, and destination
jid) or a publish/subscribe model should be supported.

**Proposed by**: [Viktor Tusa][gh:talien]

**Mentor**: [Viktor Tusa][gh:talien] (co-mentor [Gergely Nagy][gh:algernon])

**Student**:

**Deliverables of the project**:
 * A simple XMPP destination to communicate with an XMPP server, and
   deliver messages.
 * Simple message push model, or publish/subscribe model.
 * Code flexible enough to support the other model later, or at worst,
   code that is easy enough to adapt and improve upon.

**Desirable skills**:
 * Familiarity with syslog-ng on at least a strong user level
 * Stable knowledge of XML
 * Familiarity with at least one IM protocol.
 * Familiarity with the C language (deep knowledge not required, but C
   coding experience is strongly recommended)
 * Prior knowledge of the syslog-ng code base is recommended, but not required

**What the student will learn**:
 * Working with an existing, well-established software project
 * Simple, but efficient multi-threaded programming in C
 * XMPP protocol knowledge, and Instant Messaging systems model
 * Basic Bison & Flex skills, an introduction into writing parsers and grammars

<a name="sng-confvis">Configuration visualisation</a>
-----------------------------------------------------

Creating a complicated configuration for syslog-ng, especially one
that spans multiple files and uses advanced features like blocks or
junctions is no small task. Debugging them is even harder. The goal of
this project is to write a tool (of some sort) that gives one an
overview of syslog-ng's configuration: a visual graph of how the
different pieces are connected.

This tool would consist of two parts: one embedded in syslog-ng that
works on the instantiated internal structures of syslog-ng, and an
external part that does the actual visualization.

**Proposed by**: [Viktor Tusa][gh:talien]

**Mentor**: [Viktor Tusa][gh:talien] (co-mentor [Gergely Nagy][gh:algernon])

**Student**:

**Deliverables of the project**:
 * A new feature added to syslog-ng that can
   * observe the configuration in use, and
   * output enough information about the configuration that is
     required for a meaningful visualization.
 * An external tool that turns the raw information into something visible.

**Desirable skills**:
 * Familiarity with syslog-ng on at least a strong user level
 * Familiarity with the C language (deep knowledge not required, but C
   coding experience is strongly recommended)
 * Familiarity with (or willingness to learn) data structures in C and
   Glib (trees, hash maps, arrays, and so on)
 * Fundamental skill in graph theory, and theory of graph drawing
 * Prior knowledge of the syslog-ng code base is recommended, but not required

**What the student will learn**:
 * Working with an existing, well-established software project
 * How complex configuration is read and stored in syslog-ng
 * How to graphically display the complex internal state of an application

<a name="sng-zmq">ZMQ transport</a>
-----------------------------------------------------

0MQ is a high-performance messaging library, which can provide an easy
interface to in-process, inter-process and inter-node communication.
It can transport any type of payload in a fast and reliable way,
without the need of a message broker.

Using 0MQ as a transport layer in syslog-ng can provide us a flexible
way to use several messaging models (publish-subscribe, push-pull, and
so on) for distributing logs and events.

**Proposed by**: [Viktor Tusa][gh:talien]

**Mentor**: [Viktor Tusa][gh:talien] (co-mentor [Gergely Nagy][gh:algernon])

**Student**:

**Deliverables of the project**:
 * A full 0MQ transport implementation to send and receive messages
   for the client and server side.
 * A working model for a specified messaging pattern.

**Desirable skills**:
 * Familiarity with syslog-ng on at least a strong user level
 * Familiarity with message queueing (publish/subscribe model, MQ systems)
 * Familiarity with networking and the socket interface
 * Familiarity with the C language (deep knowledge not required, but C
   coding experience is strongly recommended)
 * Prior knowledge of the syslog-ng code base is recommended, but not required

**What the student will learn**:
 * Working with an existing, well-established software project
 * Simple, but efficient multi-threaded programming in C
 * Deeper knowledge of message queueing models and systems.
 * Basic Bison & Flex skills, an introduction into writing parsers and grammars

<a name="sng-source-typehint">Type hinting from the start</a>
-------------------------------------------------------------

Some of the destinations (and template functions) of syslog-ng support
a feature called [type-hinting][sng:type-hinting]: a way to give hints
to the driver about the type of a particular template. This is very
useful, but very awkward to have to explicitly type it out for every
destination that can benefit from it, when it could be done much
earlier: on the source or parser side. The goal of this project is to
implement support for sources and parsers to mark a particular value
with a type hint, which will then flow through the whole system. This
requires extensive architectural work, to find the right spot to
implement the feature at, without noticable loss of performance.

 [sng:type-hinting]: http://asylum.madhouse-project.org/blog/2013/09/05/what-is-cooking-in-syslog-ng-3.5/#f:type-hinting

**Proposed by**: [Gergely Nagy][gh:algernon]

**Mentor**: [Gergely Nagy][gh:algernon]

**Student**:

**Deliverables of the project**:
 * *in progress...*

**Desirable skills**:
 * Strong syslog-ng knowledge, at least on a user level
 * Experience with the C language, in the areas of performance
   optimisation, memory model, and locking.
 * An architectural view, and experience with working on larger,
   deeply inter-linked code bases.

**What the student will learn**:
 * *in progress...*

<a name="sng-config-management">Integration to config management systems</a>
-------------------------------------------------------------

Config management and deployment automation systems are more widely
used in the cloud era. Puppet, Chef, Salt are the most known ones, but
they lack the proper plugin for syslog-ng configuration. The goal of
this project is to create a plugin for one or more of these systems to
model syslog-ng configuration objects and generate actual
configuration from the model.

**Proposed by**: Peter Czanik

**Mentor**: [Viktor Tusa][gh:talien] (co-mentor
  Balázs Benedek)

**Student**:

**Deliverables of the project**:
 * Syslog-ng config management plugins for Chef, Puppet, or Salt.

**Desirable skills**:
 * Strong syslog-ng knowledge, at least on a user level
 * Experience with config management systems, either in Chef, Puppet, or Salt.
 * Some Python or Ruby coding knowledge

**What the student will learn**:
 * Creating plugins for popular config management systems
 * Deeper syslog-ng knowledge
 * How to model complex configurations.
