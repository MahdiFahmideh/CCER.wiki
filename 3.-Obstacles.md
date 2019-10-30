## O1 - Cloud Outage	
A cloud service may suffer from outages for reasons such as going out of business, being the subject of regulatory action, or the outage of contact system.	

Availability,	

I , II , III , IV , V ,	

S2 , S44 , S58 ,

## O2 - Service Failure	
Cloud service maybe unavailable by service consumer due to reasons such as network congestion, hardware failure, service middleware failure, or faults on various elements of the service platform.	

Availability,	

I , II , III , IV , V ,	

S2 , S9 ,

## O3 - Service Transient Fault	
Cloud service maybe temporarily unavailable due to network traffic load or restarting by administrators after a failure.	

Availability,	

I , II , III , IV , V ,	

S2 , S9 ,

## O4 - Tenant Interface	
Several tenants maybe in run on the same cloud and negatively affect the system data security	

Security,	

I , II , III , IV , V ,	

S59 , S60 , S88 ,

## O5 - Un-Customisable Scalablity	
The scalability rules may not be flexible and merely controlled and managed by service provider.	

Scalability, Customizability,	

II ,	

S10 , S11 ,

 ## O6 - Scaling Latency	
Cloud service may have delay in providing resource requested by service consumer due to reasons such as a server workload in the region, the rate of load acceleration, or quotas imposed by the cloud service provider.	

Scalability,	

I , II , IV , V ,	

S12 , S13 , S14 ,

## O7 - Browser Vulnerabilities	
Cloud consumer who connects to cloud services by a Web browser might be attacked by malicious tenants.	

Security,	

I , II , III , IV , V ,	

S15 , S16 ,

## O8 - Code Disruption	
System codes that are executing in the cloud maybe accessed and disrupted by other tenants are in operation in the same cloud service.	

Security,	

I , V ,	

S6 , S17 ,

## O9 - Cloud Attack	
Malicious tenants can disrupt cloud service functionalities.	

Security,	

I , II , III , IV , V ,	

S16 , S17 , S45 , S58 ,

## O10 - Extra Security Cost	
There might be an extra cost to address security if system components are deployed across different cloud server with complex relationships and security configuration, which demands provider-independent techniques to establish a security and configuration context. Service consumer might be responsible for locking ports, patching the operating system, running an anti-virus software and enforcement of access control policies.	

Reduced IT Cost,	

I , II , III , IV , V ,	

S6 , S26 , S28 ,

## O11 - Lack Of Control On Code Execution Location	
Executing of a system in the cloud might not be fixed to a geographical location and rather the system may move from one physical server to another one during its lifetime. The decision on the execution location of the system is based on factors such as load balancing mechanism of cloud, network and server performance and availability, and even characteristics of the current consumer.	

Security,	

I , V ,	

S17 , S19 ,

## O12 - Lack Of Control On Data Location	
Sensitive data may move to the outside the organization network or country . There is no assumption where the location of the data is.	

Security,	

II , III , IV , V ,	

S12 , S20 , S21 ,

## O13 - Data Remanence	
The residual representation of data after finishing system execution on the cloud server may cause unwilling disclosure of private data.	

Security,	II , III , IV , V ,	S22 ,

## O14 - Data Interruption	
Tenants or subcontractors of cloud providers may get access to system data and affect data confidentiality.	Security,	

II , III , IV , V ,	

S29 ,

## O15 - Session Hijacking	
A malicious tenant may use a valid session key to get authorised access to use system using cloud service.	

Security,	

I , II , V ,	

S29 ,

## O16 - System Source Codes Propriety	
Cloud provider, its subcontractors, or tenant may get access to all system codes/algorithms which might be confidential.	

Security,	

I , II , V ,	

S17 ,

## O17 - Vendor Lock -In	
System owner is dissatisfied with cloud service but it cannot easily and inexpensively transfer its system and data to another platform or in - house.	

Interoperatibilty, Portability,	

I , II , III , IV , V ,	

S50 , S51 , S52 ,

## O18 - Traversal Vulnerability	
A malicious tenant may damage resources that are used by other tenants.	

Security,	

I , II , III , IV , V ,	

S59 , S60 , S61 , S62 ,

## O19 - Incompatible Pluggable Cloud Services	
At runtime, system might be plugged to a cloud service which is incompatible with the other cloud services.	

Interoperatibilty, Portability,	

I , V ,	

S23 ,

## O20 - Incomplete APIs	
Cloud service provider lacks providing a rich set of API s.	

Customizability, Interoperatibilty, Portability,	

I , II , IV , V ,	

S24 ,

## O21 - Incompatible Data Types	
Data types used in legacy and cloud service are incompatible.	

Interoperatibilty, Portability,	

I , II , IV , V ,	

S12 , S38 ,

## O22 - Operating System Incompatibility	
System components are distributed and moved among cloud servers with different operating systems which might be incompatible for managing, representing, and formatting virtual machines.	

Interoperatibilty, Portability,	

I , V ,	

S25 , S26 , S27 ,

## O23 - Machine -Image Incompatibility	
Virtual machines are moving between different cloud platforms but each platform has different underlying implementation for virtual machines.	

Interoperatibilty, Portability,	

I , V ,	

S39 , S40 ,

## O24 - Virtual Machine Contextualization Incompatibility	
Virtual machines are moving between different platforms but each platform may use different methods for customizing the context of virtual machine such as setting the operating system's username and password.	

Interoperatibilty, Portability,	

I , II , V ,	

S39 , S40 ,

## O25 - API Incompatibility Across Multiple Cloud	
Cloud service may offer APIs to implement systems or virtual machines which might be incompatible with each other services.	

Interoperatibilty, Portability,	

I , V ,	

S25 , S26 , S27 , S30 , S40 ,

## O26 - Message Passing	
Message passing between system and cloud services or among system components deployed on cloud servers might be unsecure and accessed by malicious tenants . Also, message size might be large affecting system performance.	

Security, Performance,	

I , II , III , IV , V ,	

S12 , S45 ,

## O27 - Performance Variability Of Cloud Service	
Workload variability, virtualization overheads, or resource time - sharing of cloud server may have negative effect on the system performance operating in the cloud.	

Performance,	

I , II , V ,	

S12 , S31 , S32 , S93 ,

## O28 - Geographical Distance	
High distance between system components that are distributed and 45 deployed on cloud servers may cause increased latency when accessing or manipulating the data.	

Scalability, Performance,	

I , II , III , IV , V ,	

S12 ,

## O29 - Low Middleware Performance	
A cloud service may have been built on several layers of middleware, from the guest operating system of the VM to the data -centre resource manager, which each middleware may impact on the system efficiency.	

Scalability, Performance, Testablity,	

I , II , IV , V ,	

S32 ,

## O30 - High Cancellation Fees	
Cloud service provider may force a consumer to a long term commitment and consumers' early exit may causes forfeit.	

Reduced IT Cost,	

I , II , III , IV , V ,	

S33 ,

## O31 - Inflexible Pricing Model	
Cloud service provider may not offer a billing model based on the service usage and limit consumer to flat rates or usage thresholds.	

Customizability,	

I , II , III , IV , V ,	

S34 ,

## O32 - Extra Testing Effort	
The test of system which may be deployed on multiple cloud servers may needs testing connectivity of local components and those deployed on cloud servers along with adding a new dimension of test such as elasticity, multi -tenancy, interoperability, and elasticity.	

Customizability, Testablity,	

I , II , III , IV , V ,	

S37 , S41 , S42 , S95 ,

## O33 - Learning Curve	
Learning a new programming style, concepts, APIs, tools , and understanding organisational impact of the cloud technology might be time consuming.	

Reduced IT Cost,	

I , II , III , IV , V ,	

S43 ,

## O34 - Loose Of Control Over Resources And Updates	
Loss of control over resource management and their update.	

Customizability,	

I , II , III , IV , V ,	

S45 , S46 ,

## O35 - Bargaining Power Of Provider	
Cloud provider may get bargaining power in the future for example by raising service fee prices or refusing to invest maintenance backward compatible interface.	

Customizability,	

I , II , III , IV , V ,	

S48 , S49 ,

## O36 - Proprietary APIs	
Proprietary cloud APIs may impede integration of cloud services with legacy systems.	

Customizability, Portability, Interoperatibilty,	

I , II , III , IV , V ,	

S53 , S54 ,

## O37 - Licensing Issue	
Software is charged per instance mode l but cloud server creates several instances in the case of workload occurrence which might be contradictory with software licensing .	

Reduced IT Cost,	

I , II , IV , V ,	

S45 , S55 ,

## O38 - Department Downsizing	
The maintenance team of legacy systems may become downsize as some of their responsibilities are outsourced to cloud providers.	

Reduced IT Cost,	

I , II , III , IV , V ,	

S44 , S56 ,

## O39 - Resistance To Change	
Users/staff may resist against moving to the cloud due to change in their positions and organisational structure.	

Reduced IT Cost,	

I , II , III , IV , V ,	

S36 , S40 ,

## O40 - Non-Compliancy	
Users or standard regulations don't consent to move personal/organisational data to the cloud.	

Reduced IT Cost,	

I , II , III , IV , V ,	

S57 ,

## O41 - Extra Management Effort	
Maintaining a system deployed in several clouds takes extra effort such as keeping relationships with cloud providers , change of providers, and monitoring.	

Reduced IT Cost,	

I , II , III , IV , V ,	

S44 ,

## O42 - Backward Incompatibility	
System might not be easily switched between on -premise and cloud environments.	

Portability,	

I , II , III , IV , V ,	

S77 ,

## O43 - State -Based Dependency	
System may heavily depend on contextual data, storing on server or client, such as configuration changes to operate and remain consistent from one session to another one.	

Scalability, Performance,	

I , II , V ,	

S71 , S91 ,

## O44 - Incompatible APIs	
Legacy system APIs and cloud's APIs are incompatible.	

Interoperatibilty, Portability, Reduced IT Cost,	

I , II , III , IV , V ,	

S12 , S43 ,

## O45 - Network Latency	
Connection speed between on premise and cloud is low due to latency in on -premise network or latency of internal cloud network.	

Scalability, Performance,	

I , II , III , IV , V ,	

S12 ,

## O46 - Browser Latency	
The browser in the on -premise environment is working slowly.	

Scalability, Performance,	

I , II , III , IV , V ,	

S12 ,

## O47 - Service Latency	
Latency in performing cloud service due to obstacles O7, O28, O46, and O45.	

Scalability, Performance,	

I , II , III , IV , V ,	

S12 ,

## O48 - Incompatibility Of Legacy System And Cloud Service	
Incompatibility between legacy system and cloud services due to obstacles O21, O22, O23, Q24, and O25.	

Interoperatibilty, Portability, Reduced IT Cost,	

I , II , III , IV , V ,	

S12 , S43 ,

## O49 - Incompatibility Of Legacy System Data Storage And Cloud	
Incompatibility between legacy data storage and cloud database solution due to O21 and O50.	

Interoperatibilty, Portability, Reduced IT Cost,	

IV ,	

S12 , S43 ,

## O50 - Incompatible Data Operations	
Stored procedure s, views, and functions providing by cloud data store might not be compatible (either syntactically or semantically) with those defined in legacy system.	

Interoperatibilty, Portability, Reduced IT Cost,	

IV ,	

S12 , S43 ,

## O51 - Tight Dependencies	
Tight dependencies among legacy system components or dependency to underlying technologies, operating systems, programming language, or other legacy systems may obstruct individual scalability and portability of system components across multiple cloud s and on premise.	

Scalability, Portability, Testablity,	

I , II , III , IV , V ,	

S67 , S98 , S108 ,

## O52 - Inconsistency Of System Components	
Cloud data storage services may offer weaker consistency properties in the sense that it will be taken long time to have consistent data across all servers.	

Consistency,	

III , IV , V ,	

S8 , S18 ,

## O53 - Identity Theft	
An attacker may get a valid user's identity and access resources of legacy systems.	

Security,	

I , II , III , IV , V ,	

S104 ,

## O54 - Variable Price Of Cloud Resources	
The price of using cloud resources may vary depending on cloud workload across the time, particularly in a pick period. Such price variation may not be suitable for legacy systems with heavy processing tasks.	

Reduced IT Cost,	

I , II , V ,	

S112 ,

## O55 - High Cost Of Support (Specific To AWS)	
AWS is a general provider which expects its services to be used and managed by its uses independently. If a problem occurs, AWS has an expensive technical support.	

Reduced IT Cost,	

I ,	

S102 ,

## O56 - Unreliable IT Support (Specific To AWS)	
The quality of IT support by AWS might be a risk.	

Reduced IT Cost,	

I , III , V ,	

S100 ,

## O57 - Varying Support Fee (Specific To AWS)	
AWS support fees vary on a sliding scale tied to monthly in a way that support costs may grow quickly if system performs heavy tasks.	

Reduced IT Cost,	

I ,	

S101 ,

## O58 - Vulnerable Security (Specific To AWS)	
Amazon simple storage service (S3) may be accessible via SSL (secure socket layer) encrypted end points, implying that it is the user's responsibility to encrypt data before storing into S3.	

Security,	

III ,	

S103 ,

## O59 - Injection Attack (Specific To AWS)	
An attacker may hijack user accounts by creating, modifying, and deleting virtual machine images, and changing administrative passwords to control interfaces used to manage cloud computing resources (e.g. S3 or EC2).	

Security,	

I , III ,	

S104 ,

## O60 - Inflexible Cost Model (Specific To Azure)	
Azure computes the cost of recourses that were used per minute with rounding up service usage to the nearest minute. In other words, if a user allocated a resource for one hour and a half, then payment is computed for the exact period of time whilst a provider like Amazon round up service consumption to nearest hour.	

Reduced IT Cost,	

I , II , III , IV , V ,	

S99 ,

## O61 - Inflexible Configuration (Specific To Azure)	
The provider may not provide high flexible hardware configurability for each virtual machine instance compared to Amazon offering high flexibility in virtual machine configuration.	

Customizability,	

I ,	

S104 ,

## O62 - Operating System Incompatibility (Specific To Azure)	
Microsoft Azure mainly supports Windows-based servers. Porting legacy systems from other platforms (e.g. Linux) to Azure might require modifying the source code to be compatible with Windows APIs and them able to execute on Azure.	

Customizability,	

I ,	

S104 , S106 ,

## O63 - Limited Geographical Zone (Specific To Google)	
Google may not provide an extensive coverage of data centres to deploy legacy systems.	

Availability,	

I ,	

S107 ,

## O64 - Inflexible Cost Model (Specific To Rackspace)	
Rackspace may offer limited pricing options and month-to-month subscriptions.	

Reduced IT Cost,	

I ,	

S102 ,

## O65 - Heterogeneous Production Environments	
The complexity and differences between production environments (e.g. cloud platform, third-party clouds, and legacy systems) related to deployments and configurations can hinder the efficiency of test.	

Testablity,	

I , II , III , IV , V ,	

S108 , S109 ,

## O66 - Costly Virtual Machine	
Virtual machine and its underlying infrastructure might be costly in terms of need for large disk storage, isolated binary and library files, memory management, and full gust operating system image.	

Reduced IT Cost,	

I , II , V ,	

S110 ,

## O67 - Incompatible Execution Environments Of System	
A legacy system which is encapsulated in a virtual machine may not be interoperable and portable across multiple cloud platforms.	

Interoperatibilty,	

I , II , V ,	

S110 ,

## O68 - Unsupported Import/Export Deployment Script	
Continuous integration scripts define an automated creating/baking and installation process of system components via virtual machine images but cloud servers may not allow export/import image function from one cloud to another.	

Continuous Delivery,	

I , II , V ,	

S113 ,

## O69 - Large Virtual Machine Size	
The size of a virtual machine, encapsulating the system, may get too high may and take time to upload it to the cloud and thus cause delay in the continuous deployment process and system release.	

Continuous Delivery,	

I , II , V ,	

S114 , S115 ,