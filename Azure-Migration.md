How to Choose an Azure Migration Company for Your VMware Migration
For years, Azure VMware Solution (AVS) gave organizations a straightforward way to move large VMware environments to Azure. They could move their virtual machines without changing their existing tools or day-to-day operations. Since the VMware license was included in the service, the move felt more like shifting workloads to another data center than adopting a new platform. Many migration partners recommended AVS as a fast, low-risk option, and it worked well for many businesses. 

That arrangement has changed for new purchases. Microsoft stopped offering AVS with VCF subscriptions included after October 15, 2025, following Broadcom's decision to require customers to bring their own portable VCF subscriptions when using VMware on hyperscaler platforms. Businesses purchasing new AVS nodes must now buy a separate VCF subscription from Broadcom. AVS still offers a faster way to move VMware workloads to Azure, but the additional licensing cost changes the financial equation. Businesses must now look more closely at their options when choosing an Azure migration company. 
What Changed and When
The change came from Broadcom, which announced new VMware licensing rules for hyperscalers beginning with its fiscal year on November 1, 2025. Under those rules, customers must purchase portable VCF subscriptions directly from Broadcom or its channel partners to use with cloud services such as AVS. 

Microsoft's update set out the key dates. AVS with VCF included stopped being sold after October 15, 2025. Pay-as-you-go nodes with the license included could continue to operate without changes through October 31, 2026. Customers who bought AVS reserved instances on or before October 15, 2025, can keep using those nodes without licensing changes until August 30, 2027, when the license-included options retire. After that, customers continue on AVS by bringing their own VCF subscription. 

Microsoft notes that the bring-your-own-license option is available in all 39 AVS regions and is priced lower than AVS with the bundled subscription. That is true for the Azure portion of the bill. The VCF subscription itself is now a separate purchase from Broadcom, so the total cost of running VMware in Azure depends on both. 
How the Licensing Works in Practice
Microsoft's documentation explains that portable VCF lets customers use a VCF subscription purchased from Broadcom with Azure VMware Solution, registered separately on each AVS private cloud. Customers provide a license or subscription key along with the Broadcom site ID, serial number, and expiration date. 

For buyers, the practical effect is that a VMware migration to AVS now involves two commercial relationships and two sets of terms. Broadcom licenses VCF by core, so the number of hosts and the cores on each host drive the subscription cost. Microsoft charges for the AVS nodes. Renewal dates, pricing changes, and contract terms from both sides affect the total. A migration plan that was attractive when everything sat on one Azure invoice needs fresh analysis now. 
Why the Fast Lift Needs a Second Look
None of this makes AVS a bad choice. It remains the fastest way to move VMware workloads into Azure without touching each virtual machine, and it suits estates with complex VMware dependencies, tight timelines, or operational teams deeply invested in VMware tooling. What changed is that AVS is no longer obviously the cheapest or simplest path. 

The main alternative is rehosting to Azure virtual machines. Each VMware virtual machine is migrated to a native Azure VM, using tools such as Azure Migrate. This path removes VMware licensing entirely for migrated workloads, opens access to Azure-native pricing options like reserved instances, savings plans, and Azure Hybrid Benefit for Windows Server and SQL Server, and positions workloads for later modernization. It also takes longer, requires more testing, and changes operating procedures, because teams move from vCenter to Azure-native management. 

Many estates end up using both. Workloads that are easy to rehost move to Azure VMs, while workloads with hard VMware dependencies go to AVS, sometimes temporarily. The right split depends on the estate, which is why the comparison matters more than any default recommendation. 
The Comparison Azure Migration Services Should Show
When evaluating Azure migration services, buyers should expect a written comparison between AVS with a customer-supplied VCF subscription and rehosting to Azure VMs. A credible comparison covers several areas. 

Cost: Include AVS node costs at realistic host counts, VCF subscription costs based on actual core counts, Azure VM costs after rightsizing, licensing benefits available on Azure VMs, storage, networking, and the one-time cost of migration for each path. Run the comparison over at least three years, because both paths have different cost curves. 

Timeline and risk: Estimate how long each path takes for the whole estate and for critical workloads, and identify which workloads carry the most migration risk on each path. 

Operations: Describe how the team will run each environment, which tools change, and what training or support is needed. 

Future flexibility: Explain how each path affects later modernization, such as moving databases to managed services or containerizing applications. 

A partner that presents only one option, without showing the other, is making a choice on the customer's behalf. Sometimes that choice is right. The customer should still see the reasoning. 
Questions That Reveal an Azure Migration Company's Approach
Conversations with Azure migration consultants can quickly show whether they have adapted to the licensing change. Useful questions include how they now compare AVS and Azure VM rehosting, how they estimate VCF core costs for a given estate, how they treat customers with existing AVS reserved instances that expire in August 2027, which workloads they typically recommend for each path and why, and how they handle a mixed approach with some workloads on AVS and others on Azure VMs. 

Listen for specifics. A partner that can explain core-count estimates, timeline differences, and operational changes in plain terms understands the new economics. One that still describes AVS as a no-cost-difference shortcut may be working from outdated assumptions. It is also worth asking how the partner is paid. Some partners earn incentives or margin on particular services, which can shape recommendations without anyone intending to mislead. A partner that discloses those arrangements, and still recommends the path that fits the customer's numbers, is easier to trust. 
Azure Cloud Migration Planning for Existing AVS Customers
Organizations already on AVS face their own decisions. Those on license-included reserved instances have until August 30, 2027, before needing a portable VCF subscription. That runway is useful, but it is not long for a large estate. Over the next year, they should compare renewing on AVS with their own VCF subscription against gradually rehosting workloads to Azure VMs, and decide which workloads belong where. 

Pay-as-you-go customers on license-included nodes had until October 31, 2026, to bring a VCF key. Those who did so should still review whether every workload needs to stay on AVS, because each host retained carries both Azure and Broadcom costs. 
Why Rehosting Takes Longer, and Why That Can Be Worth It
Rehosting to Azure virtual machines is often described as the slower path, and it usually is. Each virtual machine must be assessed, replicated, tested, and cut over. Drivers and agents change. Backup, monitoring, and patching move from VMware-centric tools to Azure-native ones. Network configurations need redesign, because Azure networking works differently from vSphere networking. For a large estate, that work adds months. 

The extra time buys several things. First, it removes VMware licensing for every workload that moves, which matters more now that VCF is a separate purchase. Second, it creates a natural moment to rightsize. Virtual machines sized years ago for peak loads that never arrived can shrink to match actual usage, and Azure pricing options reward that discipline. Third, it opens the door to Azure-native services. Once a workload runs on an Azure VM, moving its database to a managed service, adding autoscaling, or containerizing parts of the application becomes a smaller step. 

A well-planned Azure cloud migration usually sequences rehosting in waves, starting with simpler workloads to build experience and confidence, then moving to more complex systems. Teams learn the new tooling on low-risk servers before they touch critical ones. That learning curve is part of the cost of the slower path, and part of its value. 

AVS, by contrast, preserves existing operations almost unchanged. For organizations under severe time pressure, such as a data center lease ending in months, that advantage can outweigh everything else. The point is to make the trade-off explicit. A partner should explain what the customer gains and gives up on each path, rather than presenting speed or savings in isolation. Buyers comparing Azure migration solutions should look for that candor as much as for technical depth. 
Beyond Licensing: Other Selection Criteria
Licensing is the newest factor, but it is not the only one. Strong Azure cloud migration experts also bring experience with landing zone design, security baselines, identity integration, network connectivity, and governance. They should have a clear method for discovery and dependency mapping, a testing approach that protects critical applications, and the ability to support operations after migration. 

References matter. Ask to speak with customers who completed VMware migrations to Azure since the licensing change, and ask what surprised them. Partners whose customers describe accurate estimates and smooth cutovers are worth more than those with the largest list of certifications. 
A Representative Scenario
Consider a regional bank with 600 VMware virtual machines across two data centers, planning to exit one data center within 18 months. Its first proposal recommends moving everything to AVS, based on assumptions from before the licensing change. 

The bank asks for a comparison. The revised analysis shows that 420 virtual machines are straightforward to rehost to Azure VMs, with significant savings from rightsizing and licensing benefits. The remaining 180 run applications with VMware-specific dependencies and tight change windows. The bank moves those 180 to a smaller AVS footprint with its own VCF subscription, and rehosts the rest over 15 months. Total three-year cost comes in well below the all-AVS plan, and the AVS footprint is small enough to retire later as applications are modernized. 
Choosing on Current Economics
The removal of bundled VCF licenses has changed the cost considerations for VMware migrations to Azure. Before choosing a migration approach, businesses should expect an Azure migration company to compare AVS with a separately purchased VCF subscription against rehosting workloads to Azure VMs. The comparison should cover costs, timelines, risks, and changes to daily operations for each workload. This helps businesses make decisions based on current pricing rather than assumptions that may no longer hold true. The fastest migration route may seem convenient, but it only makes sense if the overall cost justifies the choice.
