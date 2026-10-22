# Is an IBM i Migration to Azure Worth It If the Code Stays the Same?

A logistics company runs its transportation management system on IBM i in a co-located data center. With its hardware lease ending and the data center contract up for renewal, the company considers an IBM i migration to Azure. The proposed lift-and-shift approach promises to move its workloads to the cloud with minimal or no application code changes.

The migration succeeds technically. The system runs on IBM Power infrastructure hosted in Azure data centers, performance remains comparable, and users notice little difference. Yet, a year later, the business still relies on the same batch jobs, green-screen interfaces, and nightly file transfers.

This scenario highlights an important consideration for organizations planning to migrate AS400 to Azure: moving IBM i workloads to the cloud does not automatically modernize applications or deliver new business capabilities.

A lift-and-shift migration can reduce data center dependencies and simplify infrastructure planning. However, the greater business value often comes from integrating IBM i applications and data with Azure analytics, AI services, APIs, and modern applications. Without an integration roadmap, an IBM i migration to Azure can amount to little more than a change in hosting infrastructure.

## How Does IBM i Migration to Azure Work?

IBM i cannot run on standard x86 virtual machines because it requires IBM Power hardware. Microsoft's Azure Architecture Center describes how to migrate IBM i workloads to Kyndryl Cloud Uplift, formerly Skytap on Azure, a service that runs IBM Power infrastructure inside Azure data centers.

The reference architecture uses native IBM i backup tools, such as GoSave or Backup, Recovery, and Media Services (BRMS), together with Azure Data Box Gateway and Azure Blob Storage, then restores systems into logical partitions in the Azure environment.

Microsoft's documentation notes that this approach hosts migrated IBM i partitions without requiring application refactoring and places them close to workloads running natively on Azure to minimize latency. It also describes scenarios in which organizations migrate complete IBM i workloads and modernize them using native Azure services such as advanced analytics and machine learning.

## What Are the Benefits of Migrating AS400 to Azure?

A lift-and-shift migration can deliver infrastructure and operational benefits, particularly when an organization faces an upcoming hardware refresh or data center contract renewal.

Key benefits include:

- **No hardware ownership:** No server purchases, leases, or refresh cycles.
- **Data center exit:** Reduced facility, power, and co-location costs.
- **Flexible capacity:** Partitions can be deployed and scaled on demand.
- **Backup and disaster recovery:** Use of Azure storage and regions.
- **Proximity to Azure services:** Reduced latency for integration.
- **Consolidated cloud contracts:** Benefits for organizations already committed to Azure.

These benefits matter, especially for companies facing hardware refresh or data center contract renewals.

## What Does a Lift-and-Shift IBM i Migration Not Change?

A migration that preserves existing application code also preserves much of the legacy application architecture.

Typically, the following remain unchanged unless they are addressed through a separate modernization initiative:

- **Application logic:** Remains in RPG, COBOL, and CL programs.
- **Data structures:** Remain in DDS or DB2 for i tables as they were.
- **User interfaces:** Remain the same, often using 5250 screens.
- **Integration patterns:** Batch file transfers remain unless redesigned.
- **Skills requirements:** IBM i administration and development skills remain necessary.
- **Licensing:** IBM i and related software licensing continues.

The business experiences the same system in a different location.

## How Can Azure Integration Increase the Value of IBM i Migration?

The business case for an IBM i migration to Azure becomes stronger when organizations connect their existing systems with modern data, integration, and application services.

### 1. Data Platforms and Analytics

Streaming or replicating IBM i data into Azure data services lets analysts combine it with other enterprise data, build dashboards, and run reports without extracting files manually.

### 2. AI and Machine Learning

IBM i systems often contain valuable operational and transactional data. Making that data accessible to appropriate Azure services can support forecasting, anomaly detection, and optimization models.

### 3. APIs and Integration Services

Exposing IBM i business functions through APIs managed in Azure lets modern applications, partners, and portals use them securely.

### 4. Modern User Interfaces

Web and mobile applications hosted in Azure can call IBM i services, giving users modern experiences without rewriting core logic.

### 5. Identity and Security

Integrating IBM i access with Microsoft Entra ID and Azure security monitoring can simplify identity management and improve visibility.

## How Should You Plan an AS400 Cloud Migration Strategy?

An integration roadmap should be part of the migration decision, not an afterthought.

A practical roadmap includes:

1. **Business goals:** Identify what the organization wants to achieve beyond hosting, such as real-time visibility, new customer portals, or AI use cases.
2. **Data priorities:** Determine which IBM i data sets are most valuable in Azure and how often they need to be refreshed.
3. **Integration patterns:** Select replication, change data capture, APIs, or event streaming for each use case.
4. **Data modernization needs:** Assess whether DDS files should be converted to SQL DDL and cleansed to support integration.
5. **Application priorities:** Identify which functions should be exposed as APIs first.
6. **Security and identity design:** Plan security across IBM i and Azure.
7. **Timeline and ownership:** Define responsibilities and timelines for each integration phase.

The migration itself becomes phase one of a longer program.

## What Should the Operating Model Look Like After IBM i Migration?

Moving IBM i to Azure changes the infrastructure environment, but it does not eliminate day-to-day platform management.

Depending on the service agreement, the cloud provider may manage physical IBM Power infrastructure, storage hardware, and data center facilities. The organization must still establish responsibility for IBM i operating system maintenance, program temporary fixes (PTFs), security configuration, job monitoring, backups, and application support.

Before cutover, organizations should clarify:

- Which responsibilities belong to the cloud provider, internal IT team, and managed services partner.
- Who monitors system availability, batch jobs, storage, and application performance.
- How backups, disaster recovery, and recovery testing will be managed.
- Which monitoring tools and operational procedures need to change.
- How IBM i and Azure teams will coordinate incident response and ongoing maintenance.

A clear responsibility matrix helps prevent gaps in operational ownership. Joint training, updated runbooks, and defined escalation procedures are especially valuable when IBM i specialists and Azure cloud teams need to work together.

## A Phased iSeries Migration Reduces Risk

Not every workload needs to move at once. A phased iSeries migration can start with development and test partitions, allowing teams to validate performance, backup, and networking with low risk.

Disaster recovery partitions can follow, giving the organization a cloud-based recovery site while production stays on-premises. Production moves last, once the team has confidence in the environment.

Phasing also creates early integration opportunities. Once a replica of production data runs in Azure for disaster recovery, it can feed analytics pipelines before production itself moves. This lets the business see value from the integration roadmap sooner and builds support for the full migration.

## Cost Considerations

Lift-and-shift pricing depends on partition sizes, storage, networking, and licensing. Organizations should compare:

- **Current total cost:** Hardware, maintenance, data center, power, staff time, and software.
- **Azure hosting cost:** IBM Power capacity, storage, backup, and networking.
- **Migration cost:** Planning, data transfer, testing, and cutover.
- **Integration cost:** Data pipelines, APIs, and analytics platforms.
- **Expected value:** Savings plus new capabilities enabled by integration.

If hosting cost alone is compared, the business case may be marginal. Including integration value often changes the picture.

## Technical Questions for Every IBM i Migration to Azure

Each project should answer several technical questions:

- **Hardware generation and OS support:** Which IBM Power generation the service uses and which IBM i releases it supports now and on its roadmap.
- **Performance:** Whether batch windows and interactive response times will be met.
- **Networking:** Connectivity through ExpressRoute or VPN, including latency to on-premises users and systems.
- **High availability:** Replication and failover design within Azure.
- **Backup and recovery:** Retention, testing, and recovery time objectives.
- **Licensing:** IBM i and third-party software licensing in the cloud environment.
- **Operations:** Who manages the operating system, PTFs, security, and monitoring.

IBM's lifecycle dates add urgency to the hardware question. IBM ended standard service for several on-premises Power9 models on January 31, 2026, and IBM i 7.6 runs on Power10 and Power11. Organizations should confirm how the cloud service's hardware and supported releases fit their own upgrade plans.

## Alternatives to Consider

Azure is one of several cloud options for IBM i. IBM Power Virtual Server and other managed Power cloud providers offer similar capabilities.

Organizations committed to Azure for other workloads often value proximity and contract consolidation, while others may choose based on hardware generation, pricing, or support. The integration roadmap should drive the platform choice as much as hosting cost.

## Choosing IBM i Migration Services

When evaluating IBM i migration services for Azure, organizations can ask:

- How will the migration be executed, and how long will cutover take?
- Which IBM i releases and Power hardware are supported?
- How will performance and availability be validated?
- What integration services will be delivered after migration?
- How will IBM i data reach Azure data platforms?
- Who will operate IBM i after the move?

An AS400 cloud migration partner that offers only lift-and-shift, without integration capabilities, may deliver the move but not the value.

## A Representative Plan

Return to the logistics company. Before migrating, it builds an integration roadmap with its partner. The migration moves IBM i partitions to Azure in a single weekend using backup and restore.

In the following six months, shipment and customer data begin replicating into an Azure data platform, feeding operational dashboards. Key functions such as shipment status and rate quotes are exposed as APIs for a customer portal. A demand forecasting model uses combined IBM i and external data.

The data center closes on schedule, and the business gains real-time visibility and new customer services it could not offer before.

## Conclusion

Migrating AS400 to Azure is now practical with few or no code changes, but the migration pays off most when it becomes the first step in connecting IBM i to Azure data, analytics, and AI services. Without an integration roadmap, it mainly moves the data center bill.

Explore [IBM i migration services](https://www.damcogroup.com/ibmiseries-as400-migration) for information about cloud migration planning, execution, and post-migration integration.

Before signing a migration contract, it is worth asking: **What will the business be able to do in month seven that it cannot do today?**
