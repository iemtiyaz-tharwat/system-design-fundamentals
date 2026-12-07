# Course Notes

These notes summarize the verified course coverage using the photo-sharing application as the running example. The aim is to preserve the reasoning behind each design decision—not just define individual technologies.

## How the course builds the system

1. Begin with one server hosting the application, database, and uploaded files.
2. Address CPU and memory pressure by introducing more application servers and a load balancer.
3. Reduce repeated database work with a cache.
4. Reduce the risk of machine failure through database replicas and external object storage; retain backups for recovery.
5. Define requirements and choose architecture and scaling strategies.
6. Follow requests through the system and understand how load balancing and shared state work.
7. Model data around access patterns and choose SQL or NoSQL based on the data and workload.
8. Improve database reads with indexes and caching.
9. Scale database reads with replication, then distribute data with sharding when one machine is no longer sufficient.
10. Review how the components work together in the final design covered by Chapter 18.

## Study notes

See [`chapter-map.md`](chapter-map.md) for the chapter-by-chapter coverage and the most important engineering observations.

## Practical work

The labs are documented separately under [`../02-hands-on-labs/`](../02-hands-on-labs/README.md). Practical observations are kept distinct from course explanations so that the repository does not imply that every course topic was implemented in a lab.
