# Section 3 - Compute Engine
## Typical VM approach.
* Create and manage lifecycle of VM instances.
* Load balancing and auto-scaling for VM groups
* Attach storage (physical and network storage) to your VM machines.
* Manage network connectivity and configuration of your VM.
## Hardware Machine Family
* General Purpose (E2, N2, N2D, N1): Best price performance ratio.
  * Web apps, small medium databases, dev environments
* Memory Optimized (M2, M1): Ultra high memory workloads
  * Large in-memory databases and in-memory analytics
* Compute Optimized (C2): Compute intense workloads.
  * Gaming applications.
## Hardware Machine Type
Let's take an example: **e2-standard-2**
* e2: Machine family.
* Standard: Type of workload
* 2: Number of CPUs and number GB Memory x 4.
* So e2-standard-2 is a VM for standard purpose, with 2 CPUs and 8 GB RAM.
## Images
Images are the operating system used in the VM. There are:
* **Public Images**: Provided & maintained by Google or Open source communities or third party vendors.
* **Custom Images**: Created by us for our projects.
## Networking
Each VM could have two IP addresses. Internal and external IPs.
* **External (Public)** IP are internet addressable.
* **Internal (Private)** IP addresses are internal to a corporate network.

* All VM are assigned at least one internal IP address.
* External IP addresses are ephemeral unless setup otherwise.

You can make External IP static in **VPC Network -> External IP addresses**. And creating an IP reserve.
### Static IP addresses:
* Static IP can be switched to another VM in the same project.
* Static IP remains attached even if you stop the instance. You have manually detach it.
* You are billed for a static IP when you are NOT using it.
## Simplifying VM Instance installation
* **Startup Script**: Allows you to run command after the VM first boot.
* **Custom Instance Templates**: Allows you to configure machine type, image, labels or startup script.
* Instance templates are global (unless you use zonal resources in your template)

[How to create VM instances](https://www.udemy.com/course/google-cloud-certification-associate-cloud-engineer/learn/lecture/25121438#overview)