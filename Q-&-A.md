### 1. Since db cache consistency is a complex research space with things like https://readyset.io/ and [https://www.usenix.org/system/files/conference/nsdi13/nsdi13...](https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf) it would be great to hear more specifics about what this is giving up to sidestep all that complexity.

So, many large companies, such as Meta, Google, Microsoft, and others, have done much work in this space. Our product is not intended to compete with or replace products built over time with a dedicated team.

This is intended for most companies that don't have the time, money, or mind space to build a synchronization solution that works at scale—which, again, will only work with their database schema. 

All we can say about our IP is that it has been developed over a long period and built successfully using lessons learned from handling synchronization for billions of rows. 

We can say it works reliably because it worked on a project where a large, complex enterprise application with multi-tier security was deployed to production. QA automation tests ensured that we were meeting the needs of very large enterprises from all over the world, including Walmart, FedEx, PepsiCo, Nike, DHL, and many, many others.

We have developed proprietary techniques to ensure the cache remains in sync with the database despite heavy load. We know it can handle millions of requests. No software is perfect. But we know what issues we will encounter, and we have fixed all of them for other databases over a long period of time.  You will not be able to vibe code this one.

As to the rest, you have to try it to know how well it works. We believe you got to try it out, instead of have an endless debate on whether it suits your scenario or not.

### 2. Can someone ELI5 where this is going to be valuable? If you set up Postgres read replicas, make sure your queries are covered by appropriate indexes, and your hot queries are handled by Postgres from RAM anyway - do you really need a separate Redis cache? I feel like any time I'm going to pull in Redis for a cache, it's going to be for data that I'm not interested in having guaranteed persistency for, like session tokens, and so it'll be for data that I wouldn't be storing in Postgres anyway?

We thought about this too and we spoke to a DBA about this when we were in the Alchemist Accelerator. He has been a DBA since the 1980s. He said that even though the database can use a lot of RAM and it caches data, caching to another system like Redis provides better performance, scalability and reliability. These are some of the things he mentioned:

* Databases are fairly effective in taking a one time hit for a query and caching for subsequent calls. However, it does not work very well for transactional data.
* Cursor based logic is not cached
* Certain subqueries may end up running as if it is a cursor. The optimizer chooses to change the query path and it still does row-by-row processing in many cases.

This is also what we found when we tried this for an enterprise use case. We were spending 70% less on the cloud as compared to a database only solution. A very cheap (relatively) instance of Redis was able to handle extremely large loads which would have required a significantly more expensive disk-based database.

You are using Redis for data you are not interested in having guaranteed persistency for because you have not yet encountered a system where large amounts of heavily used data are kept in sync with a cache, and it worked.

Firstly, we encountered this scenario in a company that was already using it for telematics data. It worked well — just only with their database. It has taken us a non-trivial amount of time to build a solution that works better than a custom-built sync solution that only works with a specific database schema.

That's why we did not know if we would succeed when we started, but we faced the problems and found the solutions. Then, we built a solution from scratch without many issues we encountered in production. 

We have cached our user and permissions data and evaluated security checks from the cache instead of relying on complex SQL. This is a great use case because users always want fast performance. One of the biggest things slowing down performance is evaluating security when loading a page or figuring out what menu items a user has access to.

The best strategy is to cache data which is used very frequently everywhere in the code - which is usually user information, roles, permissions, data within the base tables in your database which are referenced frequently everywhere in your code, etc.

Another note is that the latest version of Redis does support SSDs and it swaps the data between RAM and SSD based on usage. So, technically, if you use Redis Enterprise, you could get away with caching almost all your data.

### 3. No Pricing information nor an open-source project. I don't know what to do with this product.

You can use the open-source repo and evaluate against your Postgres, MongoDB or SQL Server as long as you want to.

Contact us if you need to purchase a license.

Pricing details are here: https://azuremarketplace.microsoft.com/en-us/marketplace/apps/redfly.redfly-offer-1?tab=Overview

At this time, we would rather work with customers who want to try out the solution and help us build specific features that make this more useful across the industry. 

### 4, 5, 6, 7 It'd be nice to see documentation of how it works. Is it using a replication channel for Postgres? The write-ahead log? It looks like it does schema introspection and then works off that. How does this work in scenarios where you have multi-master replication? What's the compatibility with popular Postgres extensions like PostGIS?

Refer to database documentation for the specific technology (Google/ ChatGPT):

(1) SQL Server - Change Tracking

(2) Postgres - Logical Replication

(3) MongoDB - Change Streams

### 8. How does it handle schema changes?

This is not a problem for a service that syncs from the database to Redis key-value pairs.

For our SQL Server implementation, a service restart is needed. It used to handle this, but we removed that feature because it was rarely used in production. People usually re-deploy everything with a DB schema. That entails a service restart.

### 9. What happens if the database is rebooted or crashes?

This was never an issue, even when we were targeting a very busy e-commerce system handling Black Friday/ Cyber Monday load. 
If you database really needs to be rebooted so frequently, or crashes so frequently, it should not be a big deal to also reboot our sync service along with it.

### 10. Did you really mean to leave your AES key in the code in RedflyEncryptionKeys?

It is not "our" AES key. You are supposed to change it to a different key for YOUR security before you make a request using the open-source repo.

### 11. You have not open-sourced everything

Yes. This is highly specialized software built over decades of R&D in real projects. We see no reason to open-source the whole thing because it is "too much code" for most developers. This would not be of much use other than for the handful of people who have experience building such solutions. We have spoken with many who have tried and failed before us. Our product is actively being developed and has significantly evolved into a solution that works better than having a developer hand-write data access and caching code. This is easier to do as a black box. 
