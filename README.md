# Windows Server 2019 Network Load Balancing and IIS

**Full Sail University · A.S. in Information Technology · November 2025**

I configured a two-node Windows Server 2019 cluster for an IIS lab. I set up the network interfaces and static addressing, configured an Active Directory domain with DNS, and joined the second server to the domain. I then used a separate network interface on each server for Windows Network Load Balancing (NLB).

## What I configured and checked

| Area | What I did | What I checked |
| --- | --- | --- |
| Windows networking | Configured static addressing and DNS across the two servers. | Checked the network settings in Windows before proceeding to domain and cluster setup. |
| IIS and domain membership | Added the Web Server (IIS) role and NLB feature. Configured the domain on the first server and joined the second server. | Documented the role setup and the second server’s domain join in the lab report. |
| Cluster membership | Configured a shared virtual IP, selected multicast mode, and added both servers on their secondary interfaces. | In NLB Manager, both hosts showed **Converged** after I added the second node. |

## PowerShell change and rollback

In a separate Windows Server 2019 lab, I used PowerShell to install IIS Hostable Web Core (`Web-WHC`) and then remove it. Both operations returned `Success`. I checked the feature inventory in PowerShell and used Server Manager to cross-check the change.

## How I’d verify it end to end

I’d start from a separate client and check name resolution and HTTP access to the shared virtual IP. Then I’d give the IIS pages distinct identifiers and test from multiple clients to see which node responds. Finally, I’d stop one node in the lab, repeat the client checks, and record the result. The original submission captured cluster convergence. Client traffic distribution and failover remain follow-up tests.

**Coursework evidence** · Project and Portfolio III: Information Technology, Milestones 3 and 4. The final NLB Manager capture shows both hosts in the Converged state. The PowerShell captures show the successful feature installation and removal.
