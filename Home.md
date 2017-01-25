#The pyping2 wiki

# Contents
1. [Intro](#intro)
2. [Quickstart](#quickstart)
3. [Dependencies](#dependencies)
4. [Using pyping2](#using_pyping2)
5. [Reporting](#reporting)
6. [Example script](#example)


##1. Intro<a name="intro"></a>

Pyping2 is a Python library for testing network infrastructure. There is an [accompanying Docker image](https://hub.docker.com/r/victorclark/pyping2/) which is based on Debian. If you have all the dependencies installed on your host machine, you can run pyping2 on your host, but the image takes care of all of this for you.

##2. Quickstart<a name="quickstart"></a>

An overview of the workflow:

        import pyping2
        a = pyping2.targets(["www.pingtest.com", "www.cnn.com"])
        a.tcpdump_start()
        a.tests()
        a.report()
        a.tcpdump_stop()

At this point, a CSV of test results and pcaps will be written to a timestamped directory under `pyping2_results/`.

##3. Dependencies<a name="dependencies"></a>

To use the library, there are dependencies for GNU/Linux and Python. [Check the Dockerfile](https://github.com/0victor0/Dockerfiles/blob/master/pyping2/Dockerfile) for more information.

##4. Using pyping2<a name="using_pyping2"></a>

###Import library and instantiate pyping2 object

Import the library and create an object by passing a list of URLs and timeout (optional, defaults to 10 seconds).

        import pyping2
        a = pyping2.targets(["www.pingtest.com", "www.cnn.com"])

###Dependency check

At any time check the dependencies on your system with the check() module:

        a.check()

Again, if you are working in a container based on the pyping2 image, you will 
have no problem.

###Summary

At any time show a summary of the pyping2 object with the show() module:

        a.show()
        #Target: www.someURL.com
        #Host Local IP: 10.0.1.2
        #External IP: 8.8.8.8

###tcpdump

The library also captures packets on the network interface of your choice:

        a.tcpdump_start()

Stop capture after all tests:

        a.tcpdump_stop()

pcap will write to a timestamped location under `pyping2_results`.

###Tests

To run tests, call the following:

        a.tests()

At the moment, this runs lft on the targets.

##5. Reporting<a name="reporting"></a>

After the test completed, you can generate a report `results_lft.csv` timestamped under `pyping2_results`:

        a.report()

##6. Example script<a name="example"></a>

Here's what an example script would look like (taken from [example.py](example.py):

        #! /usr/bin/python

        import pyping2

        domains = ["www.pingtest.com", "www.cnn.com", "www.amazon.com"]

        a = pyping2.targets(domains)
        a.tcpdump_start("eth0")
        a.tests()
        a.report()
        a.tcpdump_stop()

Call your script with `python yourscript.py`

