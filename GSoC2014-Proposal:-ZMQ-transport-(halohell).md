# ZMQ transport

## Abstract
In this project, a new transport layer is developed using zeroMQ which is a high performance messaging library. With the help of ZeroMQ, it will be easy to provide an interface different kinds of communication processes such as inter-process, in-process and inter-node, which is achieved by using several existing messaging models that are prevalent in communication patterns. 

## Background
In this project, a new transport layer is developed using zeroMQ which is a high performance messaging library. With the help of ZeroMQ, it will be easy to provide an interface different kinds of communication processes such as inter-process, in-process and inter-node, which is achieved by using several existing messaging models that are prevalent in communication patterns. 
1. Unix based file descriptors
2. sockets
   a. UDP (SOCK_DGRAM)
   b. TCP (SOCK_STREAM)

The basic structure to transfer the data is LogTransport which in turn is used by different structures such LogProtoServer, LogProtoClient and indirectly by various server and client based structures specified in the afsocket  module.  

The LogTransport is not the only mechanism which is the core element for asynchronous transfer of the data to a destination via Unix fd which is achieved by using queue (to store the data) and polling functionality (indicating that Unix fd is writable). 

Currently, everything is maintained by syslog-ng with the help of ivykis library which helps in asynchronous transfer of data. 

## Design and Implementation details
In this project, we aim to provide a ZMQ version of transport mechanism for transferring the data between multiple interfaces. The major reason to do is the following:
- ZMQ is highly scalable and high performance asynchronous library for data transfer supporting almost every interface that is required by syslog-ng transfer mechanism.
- By using ZMQ, syslog will not have to maintain the networking code that has been done till now. 

In order to provide the assistance of ZMQ, the LogTransport needs to be modified which is used by source and destination. We need to keep the current LogTransport and provide an abstraction such that the LogTransport becomes the base struct and the earlier basic support or ZMQ support is provided during the compile time. What I mean is that when a user configures the system, he/she will provide the option to either use zmq or the existing one that has been used by the current community. 

So, the version of struct will be of the below mentioned type:

    struct LogZMQTransport {
        void *zctx; //gint fd won’t be required. `
        GIOCondition cond;
        gssize (*read)(LogZMQTransport *self, gpointer buf, gsize count, LogTransportAuxData *aux);
        gssize (*write)(LogZMQTransport *self, const gpointer buf, gsize count);
        void (*free_fn)(LogZMQTransport *self);
    }


Here, I guess, we don’t need to use fd, as it will be already taken care by the zmq. I have used the high level c binding for ZMQ known as czmq. 

Another change that is required is in case of LogWriter which is the core part of syslog-ng and transfers the data to the destination by relying on queue as well as writes data to disk. There, the transfer mechanism can be ported to the zmq based transport mechanism where we might even not require the queue (discussion is required) which can be directly handled by the existing zmq mechanism. 

There are other difficulties such as udp based transfer (SOCK_DGRAM), but ZMQ provides pgm based udp  - a reliable multicast transfer mechanism. Thus, we need to discuss about the udp support that exists in transport-mapper-inet.c file. Besides this, we also need to decide the messaging pattern that will be used. 

Since, the ZMQ library does not provide the stream based transfer, we need to use pair based transfer, which will provide stream based transfer of the data. 

Last but not the least, I think that we can use the ZMQ based pipeline messaging pattern for the pipeline part which I have found after reading a bit about the LogPipe  struct. Though, it is still debatable which will get clarified in some time. 

## Deliverables road-map:

***
Week 1 -- Get more familiar with the latest codebase of syslog-ng and discuss about the actual implementation details with the community.
***
Week 2,3 -- Modify the LogTransport mechanism and make the required changes to the client and server, which can run only with ZMQ. 
***
Week 4 -- Submit the patch for review and design the basic tests for ZMQ base LogTransport. 
***
Week 5 -- Provide the abstraction to the LogTransport which can support the existing LogTransport mechanism along with ZMQ. This will be configured when the source code is compiled. 
***
Week 6,7 -- Implement the LogWriter mechanism with ZMQ support. 
***
Week 8,9 -- Implement the LogPipe mechanism with ZMQ support.
***
Week 10, 11 -- Test the code extensively and send the code for review and incorporate the suggestions given by the community as well as write the tests. 
***
Week 12 -- Buffer period for unexpected events. 
***

## About me:
### Name: 
Sanidhya Kashyap
### IRC Nick: 
halohell    
### Programming languages (fluent): 
C, C++, python, java, bash (scripting) 
### Version control systems: 
git, svn

### Relevant experiences: 
* I have worked in the area of virtualization from the past two years. I have been mostly exploring the live migration and its current state of the art code in QEMU/KVM. 
* I have also designed my own hybrid migration technique (pre-copy + post-copy) addressing the reliability of the post-copy algorithm as well. This work is under submission.
* I have also designed a distributed hybrid live migration technique which is also under submission. In order to make the distributed live migration work, I designed a system - NTracker, which tracks all the memory updates of each VM running on physical machines inside a cluster. The information is distributed and ZeroMQ was used for the data transfer.  
* Besides this, I do have a very basic idea about device drivers. Some of my project details can be found on my [webpage](http://researchweb.iiit.ac.in/~sanidhya.kashyap/ ).



