#Introduction:
The syslog-ng application is a flexible and highly scalable system logging application that is ideal for creating centralized and trusted logging solutions. It is an enhanced log daemon, supporting a wide range of input and output methods: syslog, unstructured text, message queues, databases (SQL and NoSQL alike) and more.

While syslog-ng-incubator is a collection of tools and modules. The purpose of Incubator is to be a place of experimental modules and an easier way to enter the world syslog-ng devlopment.

The Java module in syslog-ng-incubator provides Java destination support for syslog-ng.

#The Goal of This Project:
Implementing a destination/rewrite rule/etc. using the C programming language can be painful and difficult to maintain. The goal of this project is to make it possible to implement elements of the message processing pipeline in Java. Since there is already a Java destination in syslog-ng-incubator. The main approach is to extend this functionality, using Java Native Interface to write Java connectors for syslog-ng filters, rewrite rules, parsers, template functions and sources, also providing simple examples and detailed ducumentation on using each connector and making sure all the connectors are bug free.

#Benefits:
First it will benefit the syslog-ng, namely, it extends the syslog-ng modules making it easier for users to develop who is just familiar with Java while cannot code in C.

Second it will benefit me for long(improve my coding ability, especially when I finding an intern or a job), I will working with an existing, well-established software project using Java Native Interface, and get experience on how to extend a legacy code with other programming languages. And it will improve my cooerative abilities when communicating with the Mentors.

#Timeline:
* **Apr 27 - May 15:** Preparation(this period is Google' Official Community bounding time). During this period, I will dive deep into the sources(understand the syslog-ng and incubator's frameworks) and related documetations(syslog-ng-ose-3.6-guides and docs related to incubator, especially on filter, rewrite rules etc.) 
* **May 16 - May 24:** Get knowledge about autoconfig etc. try to figure out how to extend functionality on the existing framework
* **May 25 - Jun 1:** Design and create the skeleton before I implement, make some try to extend the codes.
* **Jun 2 - Jun 12:** Implement Java connectors for syslog-ng filters, meet every definition in the syslog-ng guide, and create unit test on codes.
* **Jun 13 - Jun 19:** Implement Java connectors for template function and make unit test.
* **Jun 20 - Jun 30:** Implement Java connectors for rewrite rules, parsers and make unit test.
* **Jul 1 - Jul 7:** Implement Java connectors for source and make unit test.
* **Jul 8 - Jul 20:** Conduct debug and performance test, making improvements, making improvements such as making code style clean and organization good etc, reconstructing the code if necessary
* **Jul 21 - Jul 31:** Fully integrate the code into syslog-ng-incubator and syslog-ng, making it configured and complied through command line correctly. 
* **Aug 1 - Aug 15:** Conduct global tests and write examples for each connectors and detailed documentation.
* **Aug 15 - Aug 23:** Revision, Deployment.

During all the work I should keep tightly with the Mentor for good coding style and organization and for efficient developing.

#Contact Information:
* **Real Name:** Binbin Xu
* **Email:** declanxu@gmail.com
* **Major:** Computer Science and Technology
* **School:** Zhejiang University, China
* **Program:** first year postgraduate pursuing a Master Degree.

#My Past Experience:
I am interested in coding, so I choose to major in Computer Science when entering Zhejiang University. Now I am a first year postgraduate student pursuing a Master Degree. I am quite familiar with C, C++, Java and Python. I am familiar with Machine Learning and Deep Learning, have used Python and other languages to do Natural Language Processing, Data Mining and Computer Vision, And have developed some Java projects and an Android App, I also use C/C++ to develop an game(based on cocos-2d framework) when I worked as an intern in a game company. Further I have working under Unix-like system more than 2 years. So I think my past experience satisfies the requirements of this project, And I am willing to learn more in this project.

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