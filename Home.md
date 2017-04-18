Welcome to the Remy-in-ns3 wiki!


**Week 1:** Read the TCP ex Machina: Computer-Generated Congestion Control paper by Keith Winstein and Hari Balakrishnan and understood the basic motive and principle behind Remy. Read summary of the paper [[here|Remy Paper Summary]].

**Week 2:** 
* Tried to reproduce results of Remy, but a makefile error was observed. 
* Met course instructor on how to proceed further. Conclusions derived from meeting:
1. Obtained the required version of Google Protocol Buffers to reproduce results of Remy.
2. Instructed to find out how the main ML module is interfaced with the NS2 module.
3. Instructed to find out how the tcp-rational protocol files have been merged with the current NS2 code.

Got a reply from Keith Winstein instructing us to read the Learnability paper mentioned in the TCP Ex Machina website.

**Week 3:** 
* Reproduced results of Remy by following the [Learnability Paper](http://web.mit.edu/keithw/www/Learnability-SIGCOMM2014.pdf).

**Week 4:**
* Understood how the machine learning has been integrated and used with TCP.

**Week 5:**
* Understood the code of TcpRational.h and TcpRational.cc from remy reproduce in ns2.

**Week 6:**
* Figuring out the suitable functions to be added in ns3 and also the parameters to be used.
* Generated all the object files using newer version of google protocol buffer.
* A basic skeleton code was made, with two new files that needed to be added to ns3.

**Week 7:**
* Coding and debugging of a new TCP- TCP Rational in ns3.