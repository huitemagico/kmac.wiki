# kmac
![Visitas](https://komarev.com/ghpvc/?username=huitemagico&repo=kmac&color=blue)
![Visitas Página](https://hits.sh/github.com/huitemagico/kmac/wiki/Home/)
[![Hits](https://hits.sh/github.com/huitemagico/kmac/wiki/Deliverables-proposal.svg)](https://hits.sh/github.com/huitemagico/kmac/wiki/Home/)
# About this doc 
Home page of wiki December 31 2023 ;<br>
 Updated January 11, 2025 
 See KMAC System Context paragraph
 See Summary <br />
 Updated January 28, 2025 . Adding the "idea" project for #BetterOnStellar.<br> 
For this, see [Home of podaidvac wiki](https://github.com/huitemagico/podaidvac/wiki)
<br>

# KMAC wiki
## Guided tour
Guided tour of the KMAC documentation. This page assumes that the reader should follow a sequence from a broad view of the program, then try  to run and test the example execution, and reviewing some implementation details.
<br> <br>
Note: In addition to the 'Main Index' on the right side, **it can be useful to open the 'Pages' option** on the same Index.
<br><br>
Note2: **Important! December 31!** [Final Version Deliverables](https://github.com/huitemagico/kmac/wiki/Deliverables-%E2%80%90-Final--Version).
<br>
The link above is useful also as another review order and **includes the description of the** [proposed deliverables](https://github.com/huitemagico/kmac/wiki/Deliverables-proposal) **and a comparison of the final achievements**.
<br>
## Broad view
### System Context
Please see the explanation of the following diagram at
[System Context Page](https://github.com/huitemagico/kmac/wiki/System-Context)
![System Context](https://github.com/huitemagico/kmac/blob/main/pictures/block_context.jpg)

### What is KMAC?
KMAC is the project for building a contract, with the [SOROBAN-SDK tools](https://soroban.stellar.org/).<br>
KMAC implements a Finite State Machine [template](https://github.com/huitemagico/kmac/wiki/Design-Patterns#design-the-template-approach) with the purpose of simplifying new developments using this pattern.<br>

![Vending Machine Example](https://github.com/huitemagico/kmac/blob/main/pictures/kmcorefsmdiagram10.vpd.png)

The KMAC program has implemented the template and has provided an example of using this template. 

Really, we could see KMAC as [three different points of view](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#what-is-kmac-the-three-views-of-kmac-), depending of your interest:<br>
(1) The KMAC template program, (2) the KMAC Vending Machine model application example, and (3) the KMAC user extensions feature.

### KMAC program VERSION
The "production version" is 1.0.0 December 31, 2023
<br>
### Developer platform 
KMAC is built using [Soroban](https://soroban.stellar.org/),Rust-based smart contracts platform.

### About the "extensibility" feature of KMAC-
KMAC provide [extensible functions capabilities](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90extending-feature:-How-add-user-functions).<br>
This means that you can implement other examples of systems based on Finite State Machine model,  **without the need to code the logic** of the Finite State Machine flow. You only need to focus on programming the specific 'user' functions for your new model.

See the next image "KMAC architecture diagram"
![kmac Architecture Diagram](https://github.com/huitemagico/kmac/blob/main/pictures/kmac03.vpd.png)

### About the actors involved in KMAC
![Actor use cases](https://github.com/huitemagico/kmac/blob/main/pictures/actorsusecases.vpd.png)
[Actors Use Cases](https://github.com/huitemagico/kmac/wiki/KMAC-actors-use-cases)

### About the design patterns
The KMAC project intends to utilize [well-known design patterns](https://github.com/huitemagico/kmac/wiki/Design-Patterns).<br>
The primary goal is to practice implementing these features. The intention is to provide easily understandable and reusable components through this approach. This aligns with the final goal of KMAC, which is to be an Educational Project.

## For installing the environment 
Please refer to [kmac setup](https://github.com/huitemagico/kmac/wiki/KMAC-Setup)

## For knowing more about the program

The steps for deepen in KMAC are:<br>
(1) [Setup the program](https://github.com/huitemagico/kmac/wiki/KMAC-Setup) <br>
(2) [What is KMAC-3 views](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#what-is-kmac-the-three-views-of-kmac-)<br>
(3) [KMAC Design patterns](https://github.com/huitemagico/kmac/wiki/Design-Patterns) <br>
(4) [Configuring Network and identities](https://github.com/huitemagico/kmac/wiki/Configuring-network-and-identity)<br>
(5) [Technical description of KMAC](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90technical-description)<br>
(6) [User Manual](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual)<br>
(7) [How to add user functions](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90extending-feature:-How-add-user-functions)<br>


## Table of contents 
At the "Main Index" (at the 'side bar' of the page) you could use it for thematical browsing of the documentation.<br>
Also, take a look at the 'Pages' link, placed over the 'Main Index'.
<br>
For easier navigation of the documentation, you can use the table below (alphabetically ordered).
| Content| Link |Purpose|
| --- | --- |---|
| architecture| [KMAC architecture](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90technical-description#the-kmac-architecture-diagram) |Review of KMAC architecture|
|buyer process| [Vending Machine example](https://github.com/huitemagico/kmac/blob/main/pictures/kmacbuyerfsm01.png)|Buyer process|
|dashboard| [dashboard](https://github.com/huitemagico/kmac/wiki/Design-Patterns#coding-the-kmac-dashboard-utility-for-inspecting-results) |How understand the output of the vending machine program|
|dashboard| [dashboard](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#the-vending-machine-example-version-december-19-2023-output-example-and-explanation) |How understand the output of the vending machine program|
|deliverables (history of)| [deliverables (history)](https://github.com/huitemagico/kmac/wiki/Deliverables-proposal) |Deliverables description|
|deliverables page| [Deliverables main chapter ](https://github.com/huitemagico/kmac/wiki#deliverables) |Deliverables achieved description|
|finite state machine (FSM)| [finite state machine](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90extending-feature:-How-add-user-functions#the-complete-fsm-diagram-of-the-vending-machine) |Finite state machine how to|
|flow diagram| [flow diagram](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90technical-description#the-flow-diagram-of-kmac) |flow diagram|
|functions explained| [functions](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90technical-description#some-functions-explained) |description of (some) function of KMAC|
|matrix of functions| [matrix](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90extending-feature:-How-add-user-functions#m-a-t-r-i-x-n-u-m) |understand how use the matrix for build a new program |
|modules (of kmac)| [modules](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90technical-description#modules) |description of KMAC modules|
|network configuration| [modules](https://github.com/huitemagico/kmac/wiki/Configuring-network-and-identity#how-to-configure-network-and-identity) |how configure the network|
|identity configuration| [identity](https://github.com/huitemagico/kmac/wiki/Configuring-network-and-identity#how-to-configure-network-and-identity) |how configure the identities|
|SCF Dashboard | [KMAC at SCF](https://dashboard.communityfund.stellar.org/scfawards/scf-20/panelreview/suggestion/103) |KMAC at SCF|
|shell comands| [shell comands for the vending machine](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#the-vending-machine-example-the-sequence-of-command-shell-transactions-takeaways) |shell commands for run the vending machine example|
|storage management| [storage management](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90technical-description#storage-management-use-cases) |how KMAC use storage|
|security| [security](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90technical-description#notes-about-security-and-require_auth) |how KMAC deals with|
|soroban rust sdk| [soroban rust sdk instructions](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90technical-description#soroban-sdk-rust-instructions) |selected RUST instructions |
|sequence of transactions| [valid sequence trx](https://github.com/huitemagico/kmac/wiki/Valid-Transaction-sequences  |valid sequence of transactions|
|sequence diagram | [sequence diagram for Vending Machine example](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#vending-machine-example-sequence-diagram) |the sequence of transactions|
| setup KMAC | [KMAC Setup](https://github.com/huitemagico/kmac/wiki/KMAC-Setup) |how setup run and test the KMAC|
| summary (internal use) | [Summary](https://github.com/huitemagico/kmac/blob/main/pictures/stepby_a_01_summary.pdf) |Summary|
|template| [template](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#c-how-to-extend-the-template) |the template KMAC|
|template| [template design approach](https://github.com/huitemagico/kmac/wiki/Design-Patterns#design-the-template-approach) |the template KMAC|
|user transactions| [user transactions](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90technical-description#the-function11-function12-at-kmacusermodrs) |user functions how to|
|use cases-actors|[Actor use cases](https://github.com/huitemagico/kmac/wiki/KMAC-actors-use-cases)|Who-is-who at KMAC approach|
|user Manual of KMAC| [KMAC User Manual](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual) |"user manual"|
|vending machine| [vending machine](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#b-the-example-of-the-vending-machine) |The Vending Machine example|
|Vending machine FSM Diagram |[Vending Machine FSM Diagram](https://github.com/huitemagico/kmac/blob/main/pictures/kmcorefsmdiagram10.vpd.png)|
|vending machine output| [vending machine dashboard output](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#the-vending-machine-example-version-december-19-2023-output-example-and-explanation) |the vending machine output|
