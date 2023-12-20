# kmac
# About this doc 
README.md 'wikiVersion' December 20 2023 <br />

# KMAC wiki
This is the README page of KMAC.<br>
 _Note for developer:For update purposes, this page resides in local environment and is uploaded to github. wiki._

## What is KMAC?
KMAC is the project for building a contract, with the [SOROBAN-SDK tools](https://soroban.stellar.org/).<br>
KMAC implements a Finite State Machine [template](https://github.com/huitemagico/kmac/wiki/Design-Patterns#design-the-template-approach) with the purpose of simplifying new developments using this pattern.<br>

![Vending Machine Example](https://github.com/huitemagico/kmac/blob/main/pictures/kmcorefsmdiagram10sm.vpd.png)

The KMAC program has implemented the template and has provided an example of using this template. 

Really, we could see KMAC as [three different points of view](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#what-is-kmac-the-three-views-of-kmac-), depending of your interest:<br>
(1) The KMAC template program, (2) the KMAC Vending Machine model application example, and (3) the KMAC user extensions feature.

## How do I build KMAC?
The KMAC project intends to utilize [well-known design patterns](https://github.com/huitemagico/kmac/wiki/Design-Patterns).<br>
The primary goal is to practice implementing these features. The intention is to provide easily understandable and reusable components through this approach. This aligns with the final goal of KMAC, which is to be an Educational Project.

## About the architecture of KMAC-
### Extensible
KMAC providing [extensible functions capabilities](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90extending-feature:-How-add-user-functions).<br>
This means that you can implement other examples of systems based on Finite State Machine model,  **without the need to code the logic** of the Finite State Machine flow. You only need to focus on programming the specific 'user' functions for your new model.

See the next image "KMAC architecture diagram"
![kmac Architecture Diagram](https://github.com/huitemagico/kmac/blob/main/pictures/kmac03.vpd.png)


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
|template| [template design approach](https://github.com/huitemagico/kmac/wiki/Design-Patterns#design-the-template-approach) |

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


