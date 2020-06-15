# Haaukins

Haaukins is a highly accessible and automated virtualization platform for security education, it has three main components (Docker, Virtualbox and Golang), the communication and orchestration between the components managed using Go programming language. The main reason of having Go environment to manage and deploy something on Haaukins platform is that Go’s easy concurrency and parallelism mechanism.

Our primary aim to involve anyone who desire to learn [capturing the flag concept in cyber security](https://www.alienvault.com/blogs/security-essentials/capture-the-flag-ctf-what-is-it-for-a-newbie) which is widely accepted approach to learn how to find vulnerability on a system. Despite of all existing platform, Haaukins provides its own virtualized environment to you with operating system which designed to find vulnerabilities

## Docker

* Docker is primarily used to create closed network with specified challenges, each challenge has its own docker container, in this sense no one can involve others network even they share same server. To illustrate the compoenents of dockerized environment following example could be useful, let’s assume we had scan and middle in the man exercises (-which are well known challenges on cyber security field -) with two teams connected to the event, then following docker environment for this event will be created;

<p align="center">
<img src="https://hjm0hw.am.files.1drv.com/y4mbFSAjPXmUe0q1dK5ThgFDLHcZRGQX7VUmo2S9zROWMGRfv4wgS_OID1RDS_OCUr2c6w0iVRLHidHjsqcrKagzS8B_kNWsquuBdRc_A3TQdwx_X3OActfJ1iywQwv99DQ8J2lqviC66vBY_oGKQfnWDSIqjwQyV6BD8lMsmZSI-B5LVoD7cczY--COSwsGXH4gB5VGBF05XbGOi4MWHbDwQ?width=816&height=502&cropmode=none" width="816" height="502" />
</p>

* Each component of the event live in a docker container, which provides better stability and management, spinning up containers is cheap compared to other methods, in addition docker ensures environment isolation. 

## Docker Networking

* In Haaukins, docker containers should share their unique network in order to prevent any abuse over other teams’ labs. To give an example, if an event is created and a team is signed up for the event, then the team is assigned to group of docker containers which are sharing same network with Kali Linux. Since they are sharing same network, the exercises on the platform can be solved on Kali over browser connection. Corresponding illustration summarizes how docker networking structured for four teams for an event.

<p align="center">
<img src="https://hjm1hw.am.files.1drv.com/y4mV7nW-rMVJWe_Ju7z497O9Ds4M2hAyFfB1yODpBXCF3yySjkwV9o0DZJ32G6b8IRgPqKyw7teVdnNQ6rGRldmwjp_TB8Da43njE3cKGj9RLC_Bg02NcIEon7QUeP6ccx510CpNd7_WMM5Fe2K9Urtq5SyRgVf0m-MmUvoJHDK0ecWmsc2u3gCUtTCUq3f2L9NWZU5sOm7JPeO0vZiccJCtQ?width=597&height=522&cropmode=none" width="597" height="522" />
</p>

## Virtualbox 

* Virtualbox is used to manage virtual machines which are one of main component of Haaukins platform, we have created preconfigured ova file of Kali operating system, which contains all related tools to solve challenges that are existing on Haaukins platform over browser by connecting to Kali machine.  In addition to docker environment described under docker subtitle, VMs automatically connect to GUAC container to give access the user to Kali machine over browser by creating RDP connection. The illustrated diagram will have additional part regarding to VMs ; 

<p align="center">
<img src="https://htmshw.am.files.1drv.com/y4mxbIJ6Ob1Fuivu_P_pTMkhciJniBpMcTDYi7EauC7LnV20vk2DZ1oC2IdLfsQ8BO315SSE9m0BPvNc_Gd_FFi3lQGFtYg2K-tv2brmcV_mmm6tS3AjEV2FMXnMFNLSSPXnhXVo5k39vsJ3ewCMrtPRxbvxBzi62eN8XtGJslEWtHxY10KdPn5usSPEhXeX6xi56GHIzG5W7RlSgds9NV69w?width=770&height=591&cropmode=none" width="770" height="591" />
</p>

## Go Programming Language

* Go programming language is primarily used to deploy, release and manage all components of Haaukins, since Go has built-in concurrency and parallelism capacity, managing docker containers and virtual machines smooth compared to other programming languages. 

### Communication flow within Haaukins

There are number of cases where different types of protocols used to make communication reliable and consistent between componenets in Haaukins platform. Mainly used protocols are; 

-	HTTP(s), to give access a user to web interface (CTFd) of Haaukins, 
-	RDP, is used to communicate virtual machine and apache guacamole module 
-	gRPC, it is mainly used to create communication client and daemon, in this concept, client means administrator of the event. So, a client can delete, modify , list and get information about event by command line. 

Corresponding diagram illustrates how these communication protocols took place in Haaukins platform. 

<p align="center">
<img src="https://htmqhw.am.files.1drv.com/y4mOcmHlKmtBnLjIGjfgbi6GN2lpJP0ZtRl4fYNnV37ejh97elon6u8S87QMwxvqPz_ANVoA9in0pBvmj6_FYNXHQMRzcENHks1wPoRhJ3NRM-tGpzeXBS6q__lUGyMnHNKGDXTCJPd_xFeTfx1DVKyBw-aMHQwdcSa6mdY3TB0Xroq9IOC01_hxPOf2rp4EPQj-gmj6CZdxLTNGjVc2f2hYw?width=960&height=700&cropmode=none" width="960" height="700" />
</p>


### Relationship diagram 

In this section, relationship between different components within Haaukins platform will be illustrated and explained. 

-	An event can have non or multiple teams but should have at least one exercise within it. 

-	A team under an event will have just one virtual machine assigned to the team particularly, however the team could have multiple exercises which is directly inherited from event configuration which means that if an event created with three exercises them team will have automatically assigned to three exercises within it. Each team has its own isolated environment within Haaukins platform. 

Illustration of relationship between, event, team and exercises shown below

<p align="center">
<img src="https://htmthw.am.files.1drv.com/y4mPRR-eLnzcgMPSfWX5VwIvM16a8rChmMxxp4k7A11maT-40SJAmiXjdsm93QU5o8rrGc10JT6xJrl0TACiPMXEaFRNsmo2_rgh_53SafjddnQSG5NC-f3EXd_16g6L-9U22J1WNsQ8ayV20mAuYZKgq4Rp10Kcs7vK5cXLwQO1bRL3lf3ICd-Q4IZLWO3Ea5Eo00nk3scMFOIsTntxIyeyw?width=583&height=258&cropmode=none" width="583" height="258" />
</p>

