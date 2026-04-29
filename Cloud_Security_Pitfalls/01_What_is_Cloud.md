The cloud is a paradigm in which computing resources are hosted and managed by third-party providers and delivered on demand via the Internet. Users can access, configure, and pay for these services as needed, without owning or maintaning the underlying hardware. There are three main cloud service models: Iaas, PaaS and Saas.

## IaaS
Managing a server room or data center can be challenging because we are fully responsbile for its physical security, hardware stability, software updates, network routing, and many other tasks. Every IT company needs some computing power to run its business, but not every company has the expertise or resources to maintain and properly secure its own servers.

That is the problem Infrastructure as a Service (IaaS) tries to solve. IaaS is a cloud service model where computing infrastructure is provided online on demand. We can launch any virtual machines in the cloud just by clicking a button in a web GUI, without worrying about power outage and hardware failures.

Examples below:

![iaas](images/iaas.png)

## PaaS
For some companies, IaaS is not enough. For example, software developers do not want to bother with launching virtual machines. All they want is to write the source code, click a button, and see their application up and running, without caring how much and where it actually runs. Such requests are covered with Platform as a Service (PaaS), a cloud service model for simple development and hosting web applications.

Interestingly, TryHackMe also offers PaaS features, as we can create our own private or public rooms and then host them in the cloud. In turn, TryHackMe uses IaaS (Amazon AWS) to host its infrastructure, including in-room virtual machines. Other PaaS offerings include Vercel, Heroku, and Google App Engine.

![paas](images/paas.png)

## SaaS
Software as a Service (Saas) allows users and companies to launch complex applications in the cloud without installing any software on their computers. Slack, Zoom, Gmail, Dropbox, and Google Docs are among the thousands of SaaS offerings. Unlike the previous models, SaaS is always a final product that can be used by a non-technical audience. Observer comparison on the table below for a simpler understanding:

---
|SaaS|Not Saas Alternative|
|----|--------------------|
|Google Docs (Web application- saves docs in the cloud)|Microsoft Word (Desktop program, controllable updates, saves docs locally)|
|Dropbox (Web application, saves files in the cloud)|Synology NAS (Hardware device, can work offline, saves files locally)|
|MS Intune (Cloud MDM, where endpoints connect to the Microsoft servers in the cloud)|ME Endpoint Central (On-premises MDM, where endpoints connect to the local Endpoint Central server we control)|
---

It is fun to think about how we can combine the models. For example, if we develop a cat image generator, make it a public web service, and host it in AWS, we'll get SaaS on IaaS (or [CataaS](https://cataas.com/)).

    NOTE: "as a service" approach always implies some form of abstraction, where a maintenance burden is taken from us and delagated to a cloud service provider.

## Completed Tasks

![completed](images/tasks1.png)
