Reliability Design for a Critical Investment Orders Microservice

Introduction

This is the design for a new critical microservice to process investment orders. The primary quality criterion is reliability since service receives, validates, stores and processes customer orders. An order that is accepted by the system must not be lost or duplicated in case of a server failure, network failure, database node failure or data center failure.

The critical microservice in this design is the order API/middleware service. It receives investment orders from the frontend, validates them, writes them to the on-prem database, and publishes order events only after the database commit succeeds.

The hybrid architecture would be used for this design. The front end and middle ware would be deployed in AWS Cloud and the main investment orders database would be on-premises. The business cloud scalability of the application layer allows the company to retain the core financial database within the company's controlled data center setting.

Architecture


Users / Client Apps
        |
        v
Cloudflare
  - DNS
  - DDoS protection
  - Edge security
        |
        v
Imperva WAF
  - Web application firewall
  - API protection
        |
        v
AWS Cloud
  Application Load Balancer
        |
        v
EC2 Auto Scaling Groups
  - Frontend EC2 instances
  - Middleware/API EC2 instances
  - Validation worker EC2 instances
  - Integration worker EC2 instances
  - Event publisher EC2 instances
        |
        v
AWS Direct Connect
  + Site-to-Site VPN backup
        |
        v
On-Prem Data Center
  On-Prem Firewall / Router
        |
        v
Database Listener / Cluster Endpoint
        |
        v
On-Prem Database Cluster
  - Primary database
  - Synchronous standby
  - DR replica
  - Backups and point-in-time recovery

For users, the investment orders are routed via Cloudflare and Imperva WAF. The frontend and the middleware are deployed on EC2 instances in AWS, which is behind an Application Load Balancer. The middleware is then privately connected to the on-prem database via AWS Direct Connect (VPN as a backup). Typically, the database would be accessed in the on-prem data center via the database-native listener or cluster endpoint. NSX-T can be used to implement segmentation and security policy in the database network. F5 is an optional feature and should only be considered if the organization utilizes F5 for their TCP routing or global traffic management or a normal enterprise access pattern.


Compute Design

I would deploy the front end and middleware on Amazon EC2 instances for compute. This is appropriate when the organization desires complete control over the servers, operating system, runtime, monitoring agents and deployment process.

The frontend is only the user entry point. The critical microservice itself is the middleware/API layer running on EC2 instances behind the Application Load Balancer.

The EC2 instances should be deployed in Auto Scaling Groups, in at least three AWS availability zones. This will allow the LB to redirect traffic to healthy instances if one instance or Availability Zone fails.

The compute layer should consist of:

- Frontend EC2 instances for serving the web application
- Order receipt middleware/API EC2 instances
- Worker EC2 instances for validation and background processing
- Separate EC2 instances for broker or exchange communication
- Risk and compliance adapter services
- An event publisher that writes to Kafka or an enterprise messaging platform
- Auto Scaling Groups to increase or replace EC2 capacity when required
- Application Load Balancer target groups for routing traffic to healthy instances
- Launch templates or golden AMIs for uniform server builds
- CPU, memory, disk, latency, and failed health checks alarms in CloudWatch

The frontend and middleware should not be installed on single stand-alone servers. There should be a minimum of 2 or 3 EC2 instances in each layer and in different Availability Zones.

The deployment approach would be a blue-green or rolling deployment using Auto Scaling Groups for deployment. A new version can be deployed to a new set of EC2 instances and tested prior to traffic being switched to it. As the amount of errors grows, traffic can be rerouted to the previous healthy group.



Database Design

The primary database must be a highly available on-premises database cluster and not a cloud database.

It might be a database engine such as PostgreSQL, Oracle, Microsoft SQL Server or already existing enterprise database that is approved by the organization. The important thing is that the database is still located within the on-prem data center and serves as the source of truth for all investment orders.

The database design should feature:

- Single main writer database with all order transactions.
A high availability synchronous standby database.
A secondary disaster recovery data center that is an asynchronous replica of the primary data center.
- Read replicas are only used for reporting or non-critical queries.
- Point in time recovery: restore the database to a particular point in time
- Encrypted database storage
Encrypted connection between AWS middlewares and on-prem database
- NSX-T segmentation, firewall, and database roles are used to access

The middleware should only confirm an order once an order has been successfully committed into the on-prem database. Not all caches are created equal – Redis, Kafka, or any other cache is not a substitute for the database as the last line of defense.

Some of the key elements of an order record should be Order ID, Customer/Account ID, Instrument, Quantity, Order side, Status, Timestamps, and Idempotency key.


 Hybrid Connectivity Design

The network connection between the AWS environment and on-prem environment plays a crucial role in this configuration since the middleware is deployed in AWS and the database is on-prem.

I would use:

AWS Direct Connect as the main private connection
VPN as a back-up option - Site-to-Site VPN
- Wherever possible, redundant network links are provided.
- Private DNS between AWS and on-prem
For service-to-database communication, TLS or mutual TLS.
- No shared infra-structure or resources between the data center and the production system.

If on-prem database is not accessible, the application should fail in a safe manner. Should not accept new investment orders without the ability to persist them.

 How to create event and messaging designs.

The middleware should emit order events when the order has been safely stored in the on-prem database.

Example events include:

- `order.created`
- `order.validated`
- `order.rejected`
- `order.executed`
- `order.cancelled`

For this, I would apply the transactional outbox pattern. The middleware performs a write to the order and the outbox event as a single database transaction. Then a publisher service consumes from the outbox table and publishes the event to Kafka, Amazon MSK or an on-prem messaging platform.

This will help to make sure the order is stored but the event is not lost due to a service crash before publishing.


    Failover Design

Architectures should be fault tolerant. If it is an AWS front or middle end failure, then:
Auto Scaling automatically substitutes failed EC2 instances.
Only healthy instances receive traffic from the AWS load balancer.
- Remaining instances remain in instances in the other Availability Zones.

If your AWS account fails to connect to your network and you cannot ping it, you may need to:

- Direct Connect should fail over to another Direct Connect circuit or VPN.
- App should take short timeouts and make careful retries.
Don't accept new orders if the database is not accessible.

Should the database on-prem fail:

The database cluster recognizes the failure of the primary node.
Standby database is promoted, when needed.
- The database listener, cluster endpoint or DNS record is configured for the active writer.
- Middleware applies retry/reconnect logic to reconnect with the database endpoint.

In case of complete failure at the data center:

The secondary data center database replica is promoted.
The AWS middle-tier accesses the DR database endpoint through a DNS, GSLB or the database connection endpoint.
Tested recovery runbooks are adhered to.

 Backup Design

The service processes financial order data, which is why backups are critical.

In the case of the on-prem database:

Allow complete backups of the database.
- Enable incremental backups
This is to enable transaction log or WAL archiving.
- Support point-in-time recovery
- Keep copies in a different form of backup facility.
Create copies of your backups at a second data center.
- Store immutable backups as far as possible:
Restore test database on a frequent basis.

For the AWS front and middle layer:

Store infrastructure code, launch templates and deployment scripts in source control.
Automated configuration management for repeatable EC2 builds or build golden AMIs
- Persist application log and audit exports in durable storage, like S3.
Enable S3 versioning and object lock for audit data (as needed)

The most crucial step is to perform backup tests. The only value that a backup has is if the team can restore from it in case of incident.



 Proposed SLO

For the first production version of this hybrid architecture I will make a 99.9% monthly availability SLO.

This allows about 43.8 minutes of downtime per month.

I selected 99.9% as it combines AWS and on-prem components. All of these services must communicate with each other: the frontend EC2 layer, the middleware EC2 layer, Direct Connect, the VPN backup, the on-prem network controls, and the on-prem database cluster. This increases the reliability of architecture but it is also more complex than a fully cloud based architecture.

Once failover testing is successful and the operations team is well established, the target can be raised to 99.95% monthly availability.

The following are proposed SLOs:

Availability | 99.9% monthly availability, initially. 
After proven failover maturity: Future availability target = 99.95%
P95 latency | Less than 250ms for order acknowledge 
P99 latency | Order acknowledgement in under a 500ms.
No known order loss | Durability | No acknowledged order loss 
RPO: shorter than 1 minute 
RTO | less than 30 minutes, initial 

The most significant reliability guarantee is that there will be no known loss of order. The service should never say that it has received an order without the order being committed to the on-prem database.



 Conclusion

The design has the critical investment orders database on-premises and AWS as the front-end and middle-tier layer. Public traffic protected by Cloudflare and Imperva WAF, the frontend and middleware on EC2 Auto Scaling Groups, private hybrid connectivity via Direct Connect and VPN. Typically, the database can be accessed from the on-prem data center via a database-native listener or cluster endpoint, and NSX-T and firewall policies can govern access to the database segment.

The on-prem database is the source of truth; standby replication, disaster recovery replication, tested backups, and point-in-time recovery. The first version, I'd go with 99.9% monthly availability, no acknowledged order loss, RPO less than 1 minute, and RTO less than 30 minutes. Once the hybrid failover process is proven and tested, the SLO can be increased to 99.95%.
