<h1 style="text-align: center;">Zero MQ Transport</h1>
<h2>About Me</h2>
<p>Name &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; : Arun Mathew<br />University &nbsp; &nbsp; &nbsp; &nbsp;: Indian Institute of Technology (IIT) Bombay<br />Phone Number &nbsp;: +919167518620<br />Address &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; : Room #C304, Hostel 13, IIT Bombay, Powai, Mumbai, Maharashtra, India. PIN-400076<br />Timezone &nbsp; &nbsp; &nbsp; &nbsp; : UTC/GMT + 5:30 (India Standard Time)<br />IM &amp; Contact &nbsp; &nbsp; : IRC nick - arunmathew88<br />&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Skype &nbsp; &nbsp;- arunmathew88<br />&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; e-mail &nbsp; - arunmathew88@gmail.com, arunmathew@cse.iitb.ac.in<br />URL &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; :&nbsp;http://www.cse.iitb.ac.in/~arunmathew/<br />Languages &nbsp; &nbsp; &nbsp; :&nbsp;C/C++[advanced], Java [intermediate], Python [beginner], PHP [intermediate], JavaScript [intermediate], bash [intermediate]</p>
<p>I am pursuing <strong>Masters Degree</strong> in <strong>Computer Science and Engineering</strong> in India's premier Institute. Previously I was a <strong>Senior Software Engineer</strong> with <strong>Yahoo!</strong> in their Bangalore office. I also share the responsibility of Administering the Department IT Infrastructure. My research interest is in the <em>Distributed Event Based Systems</em> [DEBS] domain, which follows from my work experience on <em>high volume, low latency distributed event stream transports</em>. An open source enthusiast, who has used a lot of open source projects and made small contributions to the open source projects. I started programming from by 5th grade and has won programming competitions at state level in my 9th and 10th grade in C/C++. Over an year of my work experience was on Yahoo!'s high volume data pipeline - Data Highway, which was written entirely in C++. Specifically I was working on Data Highway's streaming pipeline called Offramp.</p>
<h2>About the Project</h2>
<p>syslog-ng already has many destination drivers and source drivers. AMQP has only a destination driver and not a source driver. This project aims at implementing a transport based on Zero MQ, a high performance low latency messaging library for intra/inter process and across the system messaging. This will enhance the performance of client - server and client - relay - server configurations of syslog-ng, especially when there are multiple servers to which we need to send the logs to. [As in the case of high availability].</p>
<h2>Deliverables</h2>
<ul>
<li>A transport implementation for zmq() to facilitate basic read/write methods.</li>
<li>A destination driver zmq() to send messages using zeromq transport.</li>
<li>A source driver zmq() to receive messages via zeromq transport.</li>
<li>Appropriate configuration options &amp; flags to operate the zeromq connection in</li>
<ul>
<li>point to point [client - server]</li>
<li>pub-sub mode [client - multiple destination]</li>
</ul>
</ul>
<h2>Timeline</h2>
<table border="1">
<tbody>
<tr>
<td width="100px">Apr 21 - May 19</td>
<td>
<p>Understand the syslog-ng source/destination driver codes &amp; design in detail. Learn any coding conventions used.</p>
<p>Understand the polling mechanisms and other designs used in syslog-ng by looking at modules/affile modules/afsocket etc and their dependencies.</p>
</td>
</tr>
<tr>
<td>May 19 - May 27</td>
<td>
<p>Implement the zmq transport methods in lib/logtransport.h</p>
<p>Specifically implement following functions in lib/logtransport.h<br />log_transport_zmq_new<br />log_transport_zmq_read_method<br />log_transport_zmq_write_method<br />log_transport_zmq_free_method&nbsp;</p>
</td>
</tr>
<tr>
<td>May 28 - Jun 3</td>
<td>Design polling and other protocol layers as necessary to facilitate the source and destination drivers.</td>
</tr>
<tr>
<td>Jun 4 - Jun 14</td>
<td>Implement polling and other protocol layers.</td>
</tr>
<tr>
<td>Jun 15 - Jun 22</td>
<td>Initial Implementation of zmq() destination driver. Tested against a test zmq server, with test cases to verify the basic working on a point to point configuration.</td>
</tr>
<tr>
<td>Jun 23 - Jun 27</td>
<td>Mid term evaluation.</td>
</tr>
<tr>
<td>Jun 28 - Jul 13</td>
<td>Initial Implementation of zmq() source driver. Tested against a test zmq client, with test cases to verify the basic working on a point to point configuration. [More time here than destination driver since this will need to make use of polling and other &nbsp;structures, so chances of bugfixing]</td>
</tr>
<tr>
<td>Jul 14 - Jul 17</td>
<td>Integration testing with basic configuration. Actual syslog-ng agent with zmq source and destination drivers.</td>
</tr>
<tr>
<td>Jul 18 - Jul 29</td>
<td>
<p>Adding configuration options and flags to the basic source and destination driver implementations so that we can tweak the zmq parameters. Adding the additional test cases to test each parameter.</p>
<p>Add configuration options for pub-sub model to support multi destination sending using transport. Add test cases for the scenario.</p>
</td>
</tr>
<tr>
<td>Jul 30 - Aug 10</td>
<td>End to end testing of all scenarios. Bux Fixing. Test case enhancements. Documentation and buffer time.</td>
</tr>
<tr>
<td>Aug 11 - Aug 18</td>
<td>Pencil Down. Cleanups, documentation enhancement, etc</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<h2>Why me?</h2>
<p>I do my masters in Distributed Event Based Systems domain, of which publish subscribe systems are a big part. I have worked with padres which is a very common pub-sub middleware, and have a brief work experience with zeromq which we tried in our submission to DEBS 2014 conference Grand Challenge. We used sockets for our Grand Challenge submission whose code is hosted in&nbsp;https://bitbucket.org/debs/c-smartplug/overview. Previously I was working in Yahoo! 's Distributed event stream pipeline called Data Highway - Offramp [written in C++], which streamed apache event log lines as events from front end web servers across the globe to analytics teams. In Offramp we used Yahoo! proprietary proxyio messaging system, in this project we need to use zmq. I have been using Linux for the past 8 years and uses the logs heavily due to my role as a Departmental sysad administering 200 Linux nodes and 8 servers.</p>
<p>This proposal if accepted would be a great opportunity for me to contribute something significant to open source. I believe with the past experience I have and familiarity with the components, I should be able to do well.</p>
<p>&nbsp;</p>
<h2>Other commitments</h2>
<p>My current semester ends by April 19th and the next semester starts in July end. Between this I might go to my home town for a week, but I would be carrying my laptop and being at home wouldn't affect work progress. In the next semester I would be having my Thesis work only, since I would be done with all my course requirements. Hence there would be ample time to spend on the completion of this project.</p>
