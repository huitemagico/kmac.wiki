# kmac
# About this doc 
README.md Version December 20 2023 <br />

# KMAC wiki
This is the main page of KMAC project wiki.

## What is KMAC?
KMAC is the project for building a contract, with the [SOROBAN-SDK tools](https://soroban.stellar.org/).<br>
KMAC implements a Finite State Machine template with the purpose of simplifying new developments using this pattern.<br>

The KMAC program has implemented the template and has provided an example of using this template. Please refer to the [User Manual of KMAC](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual), which provides a complete explanation of 'The three views of KMAC.'

## How do we build KMAC?
The KMAC project intends to utilize well-known design patterns. The primary aim is to practice implementing these features. The intention is to provide easily understandable and reusable components through this approach.

## About the architecture of KMAC-
### Extensible
KMAC providing [extensible functions capabilities](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90extending-feature:-How-add-user-functions).<br>
This means that you can implement other examples of systems based on Finite State Machine model,  **without the need to code the logic** of the Finite State Machine flow. You only need to focus on programming the specific 'user' functions for your new model.

See the next image "KMAC architecture diagram"
![kmac Architecture Diagram](https://github.com/huitemagico/kmac/blob/main/pictures/kmac03.vpd.png)


You can find the initial idea :-) and explanations in the following document:
[kmac Architecture Document](https://github.com/huitemagico/kmac/blob/main/kmac_techArchDoc.pdf)
But the updated versions are in this wiki.

### Extensibility how to
More about the design and how the extensibility feature is designed and coded, please see the 
[User manual](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual), specifically the paragraph "The three views".

Also please refer to chapter [Design Patterns](https://github.com/huitemagico/kmac/wiki/Design-Patterns)


## For installing the environment 
Please refer to [kmac setup](https://github.com/huitemagico/kmac/wiki/KMAC-Setup)
 

This is README.md file of the kmac project, at the main branch at [GitHub url](https://github.com/huitemagico/kmac) 


| Content| Link |
| --- | --- |
| KMAC Documentation main page| [KMAC wiki main page](https://github.com/huitemagico/kmac/wiki) |
| architecture| [KMAC architecture](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90technical-description#the-kmac-architecture-diagram) |
|dashboard| [dashboard](https://github.com/huitemagico/kmac/wiki/Design-Patterns#coding-the-kmac-dashboard-utility-for-inspecting-results) |
|dashboard| [dashboard](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#the-vending-machine-example-version-december-19-2023-output-example-and-explanation) |
|deliverables (history of)| [deliverables (history)](https://github.com/huitemagico/kmac/wiki/Deliverables-proposal) |
|finite state machine (FSM)| [finite state machine](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90extending-feature:-How-add-user-functions#the-complete-fsm-diagram-of-the-vending-machine) |
|flow diagram| [flow diagram](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90technical-description#the-flow-diagram-of-kmac) |
|functions explained| [functions](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90technical-description#some-functions-explained) |
|matrix of functions| [matrix](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90extending-feature:-How-add-user-functions#m-a-t-r-i-x-n-u-m) |
|modules (of kmac)| [modules](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90technical-description#modules) |
|network configuration| [modules](https://github.com/huitemagico/kmac/wiki/Configuring-network-and-identity#how-to-configure-network-and-identity) |
|identity configuration| [identity](https://github.com/huitemagico/kmac/wiki/Configuring-network-and-identity#how-to-configure-network-and-identity) |
|shell comands| [shell comands for the vending machine](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#the-vending-machine-example-the-sequence-of-command-shell-transactions-takeaways) |

|storage management| [storage management](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90technical-description#storage-management-use-cases) |
|security| [security](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90technical-description#notes-about-security-and-require_auth) |
|soroban rust sdk| [soroban rust sdk instructions](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90technical-description#soroban-sdk-rust-instructions) |

|template| [template](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#c-how-to-extend-the-template) |
|user transactions| [user transactions](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90technical-description#the-function11-function12-at-kmacusermodrs) |

|vending machine| [vending machine](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#b-the-example-of-the-vending-machine) |
|vending machine output| [[vending machine dashboard output](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#b-the-example-of-the-vending-machine](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#the-vending-machine-example-version-december-19-2023-output-example-and-explanation)) |




| Content| Link |
| --- | --- |
| Proposal of the idea (Dashboard SCF)| [KMAC at SCF](https://dashboard.communityfund.stellar.org/scfawards/scf-20/panelreview/suggestion/103) |
| KMAC Documentation main page| [KMAC wiki main page](https://github.com/huitemagico/kmac/wiki) |
| Deliverables main chapter| [Deliverables main chapter ](https://github.com/huitemagico/kmac/wiki#deliverables) |
| Documentation of Development Stage 2&3 Run Trial | [Documentation of Run Trial Version](https://github.com/huitemagico/kmac/wiki/KMAC-Stage-2-%E2%80%90-Deliverable-2-Documentation) |
| How Setup the KMAC environment  | [KMAC Setup](https://github.com/huitemagico/kmac/wiki/KMAC-Setup) |
| User Manual of KMAC| [KMAC User Manual](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual) |
|  Documentation of Development Stage-2 (Deliverable 2) | [Stage 2 -Deliverable-2] (https://github.com/huitemagico/kmac/wiki/kmac-Stage-2-%E2%80%90-Deliverable-2-Documentation) |
|  Design Patterns | [Stage 2] (https://github.com/huitemagico/kmac/wiki/Design-Patterns) |


