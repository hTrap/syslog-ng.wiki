Syed Asadullah Hussain

Germany

Skype:asadullah.hussain Phone: +4917625546902 GMT+1

Master in Computer & Systems Engineering from TU Ilmenau, Germany

Prior to my Master, I have done bachelor in Electronics Engineering (Computer Networks) from National University of Sciences & Technology, Pakistan. I have worked for 2 years on projects by Silicon Valley companies such as FireEye, Cavium, Dell and Intel from the platform of Ebryx & xFlow Research. Where I have acquire skills ranging from Software Development (C, Python), Quality Assurance to Network and System Administration.

Proposal:

My motivation is to contribute to opensource development and as my main motive is to pursue a career in systems engineering. Syslog utility development is very exciting for me. This project will involve going through the main code path of existing code base, which I am looking forward to. As I love using printf and oprofile to trace code :). I have already downloaded the tarball and am going through the code coverage.

As a reference starting point the [patch](https://github.com/balabit/syslog-ng/pull/270), is very useful.

0. Implement a dummy Source and Destination & propose a solution to the problem of when to stop syslog-ng?
**Timeline: April 1-20**

1.**STDIN:** Understand the entire flow of code. Which means that one should be able to execute all code paths (documentation + test suites). The purpose of this task is to identify the point in code where the client sends the message to the server where it is sorted and stored. This will be function where "stdin" data will be stored into syslog i.e., our input will be read as one message at a time and will be stored using the same function calls the server uses to store client messages
**Timeline: 1 May to 20 May**
2. **STDOUT:** This task involves identifying the point in code where the syslog daemon enables verbose logging for output logs to command line. Verbose logging displays the log messages as they arrive. So the same commands can be used to sort and display messages on command line.
**21 May to 31 May**
3. **Input/Output:** This is the main part of the task here we have to develop a command line utility "syslog_cmd" which will take input and output from command line and direct to to appropriate function calls idenified in steps 1 & 2.
**Solve the problem of when to stop syslog-ng?**
1 July to 30 July
The utility will also be able to read syslog-conf file from command line.

**Relevant Experience:** (I cannot post the complete projects due to legal bindings but I have uploaded an openvswitch fork with my contributions, I have mentioned exact files against each task):

[https://github.com/asadpiz/Custom-Netdev-Provider/](https://github.com/asadpiz/Custom-Netdev-Provider/)

I have extensive experience with C programming, especially relevant is the experience of modifying the command line utilities of ovs i.e., ovs-vsctl, ovs-ofctl.

**OVS development:**

    I have modified the command line ovs-vsctl/ovs-ofctl/ovs-dpctl to incorporate custom fields. (asadpiz/Custom-Netdev-Provider/blob/master/lib/ofp-util.h).
        The “ovs-ofctl add-flow” command stores the rule into the “ofputil_flow_mod” structure with values such as source/destination IPs, ports and the openflow action. This structure is passed to the add_flow function.
        In add-flow function the “action” of the rule is extracted and verified by matching it against the supported openflow actions e.g., normal, drop, flood and output. The function proceeds only if the action is supported otherwise error is thrown
    I have also modified the kernel path of OVS (for datapath stats collection). Can't upload due to legal reasons but here is the code flow:
    I have ported OVS on both Cavium & Intel platforms. (Custom-Netdev-Provider/blob/master/lib/netdev-intel.c & netdev-intel.h)