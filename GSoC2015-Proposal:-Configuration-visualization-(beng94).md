Being updated...

Project: Configuration visualization

# Project proposal
The goal of this project is to implement a new feature in syslog-ng that enables the users to visualize their configuration with all the sources and destinations.

# Benefits
This tool would give the user an overview of the configuration therefore it might make it easier to find possible bugs and leaks in the system.

# Deliverables

# Implementation
I'd like to implement this tool separate form syslog-ng. So for the configuration's visualization the syslog-ng won't be needed to be run.

Optionally the resolution of the graph will be adjustable. By default I'd like to display a directed graph, where an arc represent's the direction of the data flow and a node stands for either a source, destination, filter, rewrite or a parser.

To build up the directed graph that I need for generating the output, I'd like to use Bison, hopefully I'll be able to convert parts of the syslog-ng's grammar file. I'm thinking about parsing the log sections of the config file, then combine them. To combine separate logs, I'd like to look for the same nodes and then merge them.

For storing the graph, I'd like to use glib which is alredy beeing used by syslog-ng. As a graph representation, I'm planning to use n-ary trees.

From the stored graph I'd like to generate the output in a DOT format which can be directed into the graphviz.

For the visualization I'm plannig to use graphviz, which uses DOT format.

# Timeline
From 25 May to 2 June:
Reading documentation of syslog-ng and examining the syslog-ng's grammar file.
Getting familiar with the syslog-ng's configuration files and how it's parsed.

From 2 June to 27 June:
Implementing the basic 

From 28 June to 3 August:

From 4 August to 17 August:
Writing tests, improving documentation

From 18 August to 22 August:
Finalizing the code for the final evaluation

# About me
I'm an undergraduate student at Budapest University of Technology and Economics, Hungary learning Computer Science.

I'm interested in algorithm theory especially when it comes to performance. I always try to implement the fastest algorithms. Before I implement the actual algorithm I usually try to figure out my own algorithm, that can solve the problem. If I'm lucky I get a good solution that's nearly as fast as the 'official' one. After that I can look for the differences in my code and in the other one. I found this way of learning very useful, because this way I can understand the problem and the algorithm in depth.

I learned algorithm theory for two years, so I've seen several algorithms that might be useful for this project. I've participated in a few projects related to OpenCV, OpenGL and OpenCL. I'm familiar with C, C# and C++. I've alredy worked on a small issue (#197) at syslog-ng, so I've got a basic view of the code base.

# Contact information
Name: Tamás Bence Gedai
e-mail: gedai.bence@gmail.com
