# Two Windows web servers on AWS

**Steven Luc · Arizona State University · IFT 320 · Managing the Cloud**

I created a security group, launched two Amazon EC2 instances running Windows Server 2019 and set up a web server on each instance.

## Lab design

```mermaid
flowchart TD
  A[AWS lab] --> B[Security group]
  A --> C[EC2 instance A]
  A --> D[EC2 instance B]
  C --> E[Windows Server 2019 · Web server A]
  D --> F[Windows Server 2019 · Web server B]
```

This diagram inventories the lab components. The report did not record the exact network rules or a load balancer configuration.

## How I would check a failed request

With two servers, I can compare their behavior to narrow down a problem. These are follow-up checks, separate from the setup documented in the lab.

| Observation | Next check | Why |
| --- | --- | --- |
| One server fails locally | Check the web service and site binding on that host | A local request tests the service before involving the network |
| Both serve pages locally but one fails remotely | Compare the host firewalls and attached security groups | The difference may be specific to one instance |
| Both fail remotely | Review the client path and permitted sources for the web service | A shared network restriction could affect both hosts |

Running two web servers alone does not provide automatic failover. A useful extension would be to add health checks and test what happens when one server stops responding.

[Back to my portfolio](https://github.com/stevenluc58-pixel)
