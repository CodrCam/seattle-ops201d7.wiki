# Backup Strategies

## Full
* Everything
## Incremental
* All files changes since last incremental backup
## Differential 
* All files changed since the last full backup

# Hot & Cold sites

## Off Site Back-ups
* A **Hot Site** is ready at a moment's notice to take over for the failed production site and is the most expensive option.
* **Cold Sites** take a long time to spin up but are less costly, and super safe.
* **Warm Site** take some time to spin up but not as long as cold sites and have been middling costs to maintain

## Systems redundancy

* A **cluster** is a set of servers that work together to deliver the same service.
* **High-availability** is achieved when redundancy is implemented in the first server goes down
* **Failover** occurs when primary server fails over to the backup server


