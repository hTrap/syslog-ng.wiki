This is the idea list page, the [main page][wiki-main] contains general information about the Google Summer of Code program and syslog-ng.

 [wiki-main]: https://github.com/balabit/syslog-ng/wiki/GSoC2014

Table of contents
=================

* [XMPP destination](#sng-xmpp)
* [Config visualisation](#sng-confvis)

------------------------------------------------------------------------

<a name="sng-xmpp"> XMPP destination for syslog-ng </a>
------------------------------------------------------

The goal of this project is to deliver an XMPP destination, which can push log messages to an XMPP server as XMPP messages. Either simple messsage push, with configurable node, jid, password, and destination jid, or publish/subscribe model should be supported.

**Proposed by**: [Viktor Tusa][gh:talien]

**Mentor**: [Viktor Tusa][gh:talien] (co-mentor [Gergely Nagy][gh:algernon])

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