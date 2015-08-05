Circuit documentation

## Comparison with other systems

* [[Circuit vs. Consul]]

## Discussions

* [How to write circuit bindings for other languages](https://github.com/gocircuit/circuit/wiki/How-to-write-circuit-bindings-for-other-languages)
* [On concurrency and programming](https://github.com/gocircuit/circuit/wiki/On-concurrency-and-programming)

## Improvements suggestions
* When constructing a cluster it would be nice to not need to specify the entire Circuit URL and default (incase not specified) to joining the other host only based on IP address, assuming the tcp port is either specified or the same as current host. The command line syntax for the first host and for joining a host should be identical. 
* Additional further enhancement could be to add an option to brute auto-discover the circuit hosts with NMAP similar approach for VPC in EC2 (not supporting multicast).
* It would be nice to have in Docker-Hub a Circuit running as a Docker container. When running a cluster of hosts for PaaS which are purly based on Containers the objective is to try and not to install anything on the host (that is also an issue with Mesosphere and Kubernetes not officially supporting it yet), this result in easier updating of the hosts and better isolation.  