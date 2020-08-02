Operating Keep Nodes imply risks, as there are Collateralization and Availability requirements that must be met to avoid being penalized.
This section covers the following topics related to understanding and mitigating the risks of operating a Keep Poduction System:


[Main Risks for Operating Keep Nodes](https://github.com/Estebank97/Keep-Node-Operation/wiki/Risk-Mitigation-for-Node-Operators#main-risks-for-operating-keep-nodes)

[Undercollateralization Prevention](https://github.com/Estebank97/Keep-Node-Operation/wiki/Risk-Mitigation-for-Node-Operators#undercollateralization-prevention) 

[High Availability](https://github.com/Estebank97/Keep-Node-Operation/wiki/Risk-Mitigation-for-Node-Operators/_edit#main-risks-for-operating-keep-nodes)
- [General Considerations from the Keep Team](https://github.com/Estebank97/Keep-Node-Operation/wiki/Risk-Mitigation-for-Node-Operators#general-considerations-from-the-keep-team)
- [Kubernetes Based Deployment](https://github.com/Estebank97/Keep-Node-Operation/wiki/Risk-Mitigation-for-Node-Operators#kubernetes-based-deployment)

## Main Risks for Operating Keep Nodes
### Undercollateralization Prevention


## High Availability
###General Considerations from the Keep Team
The Keep Team wrote a detailed document that addresses many aspects of running a [Keep ECDSA Node](https://github.com/keep-network/keep-ecdsa/blob/master/docs/run-keep-ecdsa.adoc#run-ecdsa-keep) with high availability

>The Keep Network expects certain capabilites for each node running on the network. To help attain these capabilities consider the following criteria:
>
>* It is paramount that Keep nodes remain available to the Keep Network. We strongly encourage a stable and redundant internet connection.
>
>* A connection to a production grade self-hosted or third party Ethereum node deployment.
>
>* Persistent and redundant storage that will survive a VM or container rotation, and disk failure.
>
>* Each Keep ECDSA client running on the network requires a unique Ethereum operator account.
>
>* Each Keep ECDSA client running on the network requires a unique IP address or a unique application port running under the same IP.



## Kubernetes Based Deployment
To ensure High Availability of a Keep Production System by introducing Node Redundancy, a [Kubernetes](https://kubernetes.io/) based deployment is recommended. 
Refer to the [Kubernetes Deployment Section](https://github.com/Estebank97/Keep-Node-Operation/wiki/Deploy-your-Node#kubernetes-installation-guide-for-ecdsa-nodeode) for installation instructions. 

This detailed document from the Keep Team provides a lot of information about the ECDSA Node  [Run ECDSA Keep](https://github.com/keep-network/keep-ecdsa/blob/master/docs/run-keep-ecdsa.adoc#5-deployment-consideration)


