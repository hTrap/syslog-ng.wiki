#Introduction:
The syslog-ng application is a flexible and highly scalable system logging application that is ideal for creating centralized and trusted logging solutions. It is an enhanced log daemon, supporting a wide range of input and output methods: syslog, unstructured text, message queues, databases (SQL and NoSQL alike) and more.

While syslog-ng-incubator is a collection of tools and modules. The purpose of Incubator is to be a place of experimental modules and an easier way to enter the world syslog-ng devlopment.

The Java module in syslog-ng-incubator already provides Java destination support for syslog-ng.

#The Goal of This Project:
Sometimes using the C programming language can be painful and difficult to maintain. 

The goal of this project is to make it possible to implement elements of the message processing pipeline in Java. Since there is already a Java destination in syslog-ng-incubator. The main approach is to extend this functionality, using Java Native Interface to write Java connectors for syslog-ng filters, rewrite rules, parsers, template functions and sources, also providing simple examples and detailed ducumentation on using each connector and making sure all the connectors are bug free.

#Benefits:
First it will benefit the syslog-ng, namely, it extends the syslog-ng modules making it easier for users to develop who is just familiar with Java while cannot code in C.

Second it will benefit me for long(improve my coding ability, especially when I finding an intern or a job), I will working with an existing, well-established software project using Java Native Interface, and get experience on how to extend a legacy code with other programming languages. And it will improve my cooerative abilities when communicating with the Mentors.

#Timeline:
* **Apr 27 - May 15:** 
    * Preparation(this period is Google' Official Community bounding time). Dive deep into the source codes and related documentations
    * understand the syslog-ng and incubator's framework
    * have a very clear mind on the details of filters, rewrite rules, parsers, template functions and sources.
    * understand the current java language supporting architecture and the proxy between c and Java
* **May 16 - May 25:** 
    * Get knowledge about autoconfig and patches etc. that can make compiling via command line with warnings. 
    * Design and create the skeleton to extend functionality on the existing framework, and by making some small tries. And the foremost thing is to finalize the destination connector.
* **May 26 - Jun 15:** 
    * Before Implementing other connectors, I must finalize the codes for destination connector.
    * Implement Java connectors for syslog-ng filters, meet every definition in the syslog-ng guide, and do unit test.
    * since it is the begin of coding, and I also think filter is the most important part, it may need 20 days to just implement filters. 
    * adjust the design skeleton according to the implementation of filters, since the design at the beginning does not mean perfect
* **Jun 16 - Jul 5:** 
    * Implement Java connectors for template function and make unit test.
    * Implement Java connectors for rewrite rules and make unit test.
    * The above two connectors both belong to the category of manipulating messages, implement both simultaneously will benefit each other.
* **Jul 6 - Jul 15:** 
    * Implement Java connectors for parsers and make unit test. Parsers is the last step for a user when he want to extract useful information from all the log messages. So it would be implemented after the above three connectors. 
* **Jul 16 - Jul 25:** 
    * Implement Java connectors for source and make unit test.
* **Jul 27 - Aug 1:** 
    * Integrate all the Implemented Java connectors in syslog-ng-incubator, conduct debug and performance test, make improvements such as making code style clean and organization good etc, reconstruct partial codes if necessary
* **Aug 2 - Aug 7:** 
    * Fully integrate the code into syslog-ng, making it configured and complied through command line correctly.
    * Conduct global debug and performance test, make improvements
* **Aug 8 - Aug 15:** 
    * write examples for each connectors and detailed documentation.
* **Aug 16 - Aug 23:** 
    * Revisit all the codes and documentation
    * Make annotation on codes that is important or difficult for understanding
    * Deployment.

During all the work I should keep tightly with the Mentor for good understanding of syslog-ng's framework,good coding style and organization and efficient developing.

#Availability
I will be able to commit 20 or more hours per week on May, and 30-40 hours per week from Jun to Aug. And I won't participate in any internship or any other big social program.

#Contact Information:
* **Real Name:** Binbin Xu
* **Email:** declanxu@gmail.com
* **Major:** Computer Science and Technology
* **School:** Zhejiang University, China
* **Program:** first year postgraduate pursuing a Master Degree.

#My Past Experience:
I am interested in coding, so I choose to major in Computer Science when entering Zhejiang University. Now I am a first year postgraduate student pursuing a Master Degree. 
* I am quite familiar with C, C++, Java, Python and web development language.
* I am familiar with Machine Learning and Deep Learning, have used Python and other languages to do Natural Language Processing, Data Mining and Computer Vision, such as crawling web pages to extract useful information by NLP techs and news classification, implementing spam mail filter, using Caffe and cuda-convnet to do image Classification, Human Pose Estimation.
* And I have developed some Java projects(such as visualise OpenStreetMap data) and two Android Apps(one is an picture drawing app, and the other is news app)
* I also use C/C++ to develop an game(based on cocos-2d framework) when I worked as an intern in a game company.
* Further I have working under Unix-like system more than 2 years. 
So I think my past experience satisfies the requirements of this project, And I am willing to learn more in this project.

#Task Solution Link:
My solution to the simple task that Viktor asks:

[https://github.com/freesouls/syslog-ng-incubator/tree/f/for_gsoc_task](https://github.com/freesouls/syslog-ng-incubator/tree/f/for_gsoc_task)

#GSoC Proposal Link:
[GSoC2015 Proposal: syslog ng for Java (Binbin Xu)](http://www.google-melange.com/gsoc/proposal/public/google/gsoc2015/binbinxu/5629499534213120)
#references:
* [http://www.balabit.com/sites/default/files/documents/syslog-ng-ose-3.6-guides/en/syslog-ng-ose-guide-admin/html-single/index.html](http://www.balabit.com/sites/default/files/documents/syslog-ng-ose-3.6-guides/en/syslog-ng-ose-guide-admin/html-single/index.html)
* [https://github.com/balabit/syslog-ng](https://github.com/balabit/syslog-ng)
* [https://github.com/balabit/syslog-ng-incubator](https://github.com/balabit/syslog-ng-incubator)
* [https://czanik.blogs.balabit.com/BalaBit/logging/](https://czanik.blogs.balabit.com/BalaBit/logging/)
* [http://asylum.madhouse-project.org/blog/2013/12/29/the-incubator/](http://asylum.madhouse-project.org/blog/2013/12/29/the-incubator/)