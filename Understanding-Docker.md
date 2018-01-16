## What is Docker?
A software containerization platform

## What is a container?
> A container image is a lightweight, stand-alone, executable package of a piece of software that includes everything needed to run it: code, runtime, system tools, system libraries, settings.

> Containerized software will always run the same, regardless of the environment. Containers isolate software from its surroundings, for example, differences between development and staging environments and help reduce conflicts between teams running different software on the same infrastructure.  ~ via docker.com
![Docker](https://www.docker.com/sites/default/files/Package%20software%40x2.png)


## What is the difference between a container and a Virtual Machine
Containers and virtual machines have similar resource isolation and allocation benefits but function differently because containers virtualize the operating system instead of hardware. Containers are more portable and efficient.

> Containers are an abstraction at the app layer that packages code and dependencies together. Multiple containers can run on the same machine and share the OS kernel with other containers, each running as isolated processes in user space. Containers take up less space than VMs (container images are typically tens of MBs in size), and start almost instantly.

> Virtual machines (VMs) are an abstraction of physical hardware turning one server into many servers. The hypervisor allows multiple VMs to run on a single machine. Each VM includes a full copy of an operating system, one or more apps, necessary binaries and libraries - taking up tens of GBs. VMs can also be slow to boot.


## What are Images and Containers?
Images are inert, immutable, file that’s essentially a snapshot of a container. Images are created with the build command, and they’ll produce a container when started with run. 

Container are instances of Images. They lightweight and portable encapsulations of an environment in which to run applications.

<a href="https://ibb.co/nQXanR"><img src="https://preview.ibb.co/jT3Ru6/Screen_Shot_2018_01_15_at_9_34_33_PM.png" alt="Screen_Shot_2018_01_15_at_9_34_33_PM" border="0"></a>
