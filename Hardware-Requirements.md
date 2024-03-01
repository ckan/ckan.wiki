### Please note that these hardware requirements are for CKAN installations **not** using Docker

CKAN runs on a server of _normal_ capacity, but what does that mean?

For a small to medium CKAN implementation, it is recommended the frontend (Web) and backend (db and solr) run on separate machines (Physical or VM's). The following is suggested as a minimum for each machine:

* 2 CPU cores
* 4 GB of RAM
* 60 GB of disk space

If you wish to run both frontend and backend on the same machine, you will almost certainly want to use 4(+) CPU cores.

You do not want to be constrained by disk IO, often a case with budget hosting providers (`iostat -x -m 10 100` may be useful -- but ignore the first few lines)

With the prevalence of Cloud based platforms these days you could still use the above spec as a rough guide to get started. Any larger implementation of CKAN will require careful consideration of scaling **horizontally** (more nodes per layer) and **vertically** (adding computing power ie: CPU, RAM & Disk)