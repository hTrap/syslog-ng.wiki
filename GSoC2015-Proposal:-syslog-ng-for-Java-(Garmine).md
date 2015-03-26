# Syslog-ng for Java

While syslog-ng is already extensible it can mostly be done using
the C language. While C is awesome it is probably not the best idea
for every feature.

The goal of this project is to make it possible to write filters, 
parsers, rewrite rules, template functions, and even sources using
languages running on the JVM by implementing JNI connections in the
pipeline.

## Benefits

### For the project

Developing a well documented JNI for syslog-ng would not only mean 
easy development of Java modules but even giving full access to
anything that is able to run on a JVM (including not only Java but
even other languages such as Scala, Clojure, ...) and the possibility
to use libraries written for these languages while developing internals.

By providing easy access to many new (managed) languages not only 
easy tasks and plugins could be written faster but the higher number
of choices can potentially increase the number of contributors and
modules for syslog-ng.

Easier Java connectivity also has the benefit of attracting enterprise
users as large systems written in Java aren't uncommon and thus
syslog-ng can become an even more viable logging solution for such 
projects.

All in all more languages mean more people and more possibilities which
sounds like something potentially great.

### For myself

By developing such a high volume interopaility project I would get
a chance to deepen my knowledge of C, and JNI and most
importantly by the end of the summer I would have a deep understanding
of syslog-ng making usage and future contributions much more easier.

Combining my knowledge of the two popular languages will most likely
become a valuable skill that will help me in the future for both
personal projects and work opportunities and open the possibility 
to contribute to other open source projects such as LWJGL.

Although what I find the most exciting is that I may finally write 
code that will be used by many people worldwide, contributing back to 
the community which taught me programming.

## Goals, tasks & requirements

* Full JVM support:
  * Destinations
  * Filters
  * Rewrite rules
  * Template functions
  * Parsers
  * Sources
* The Java hierarchy should mimic the original C code's hierarchy
* Project must compile via command line tools
* Documentation
  * Plain old text for usage of every feature
  * Java examples for every feature
* Unit tests

## Schedule

* March 16-29

  * Getting familiar with syslog-ng code and the build system
  * Finding and fixing development issues on dev system (Arch Linux)
  * Think, write and apply a lot

* March 30 - April 26

  * Get used to using the mailing list
  * Study syslog-ng pipeline and it's components in depth
  * Examine&extend existing Java destination
  * Research JNI and the possibility to include other JVM languages

* April 27 - May 3

  * (Refine summer plans)
  * Finalize destination connectivity
  * Write missing tests, if any
  * Write documentation

* May 4 - August 10

  * Remaining elements, possibly start with filter, seems to be the most straightforward
  * TODO!

* August 10-24

  * Final polishing
  * (aka buffer weeks)

I don't plan on being away for more than a day occasionally this summer
and while I'll likely work on other issues I'll find this project is
exciting and challenging enough to guarantee that I'll spend most of
my time completing (maybe even exceeding) the target functionality.

# About me

I started coding coding around 6 years ago, first using Java and later
extending my knowledge to many other languages including C, Python,
FORTH, Active Oberon and Bash just to name a few of many. Right now
I'm an undergraduate at Budapest University of Technology.

So far I wrote OpenGL&CL experiments, an overly complicated BrainF#@k
interpreter and contributed to a game called ScrumbleShip in C.
I also developed a primitive web browser resembling the Line Mode
Browser from scratch using an own HTML parser, a JSON parser,
contributed to a Minecraft server's code and wrote many other smaller
and larger programs in Java. Due to my interest in OpenGL I also gathered knowledge about JNI.
