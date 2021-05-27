# Welcome to AlastriaID

AlastriaID is the Digital Identity project of the Identity Commission of [Alastria](https://alastria.io/en/). Our proposal for Digital Identity in Blockchain aims to provide an infrastructure and development framework, to carry out Sovereign Digital Identity projects, with full legal validity in the euro zone, following these premises:

- Enable a framework for make use of SSI usign Blockchain, with [SSI eIDAS Legal Report](https://joinup.ec.europa.eu/sites/default/files/document/2020-04/SSI_eIDAS_legal_report_final_0.pdf), also called "eIDAS Bridge"
- Follow the guidelines of the e-Identity Workshop Report, of the [EUBlockchain Observatory and Forum](https://www.eublockchainforum.eu/sites/default/files/report_identity_v0.9.4.pdf?width=1024&height=800&iframe=true)
- Compliance with eIDAS Regulation, according to [Regulation (EU) No 910/2014 of the European Parliament and of the Council of 23 July 2014 on electronic identification and trust services for electronic transactions in the internal market and repealing Directive 1999/93/EC](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=celex%3A32014R0910)
- Make the Digital Identity in Blockchain and the GRPD two complementary tools, following the recommendations described in [EUBlockchain Observatory and Forum](https://www.eublockchainforum.eu/sites/default/files/reports/20181016_report_gdpr.pdf) and the study from [European Parliamentary Research Service](https://www.europarl.europa.eu/RegData/etudes/STUD/2019/634445/EPRS_STU(2019)634445_EN.pdf)

We work with the Alastria Standards Commission, which actively participates in all international standardization bodies ([CEN-CENELEC](https://www.cencenelec.eu/), [ETSI ISG PDL](https://www.etsi.org/), [ITU](https://www.itu.int)) to complete processes of standardization of the association's processes and methodologies.

##  Alastria ID model

To understand Alastria Id model and proposal we recommend to read at least the main presentation: Alastria_Id_2019_06_11_EN.pdf, the [most current Alastria Id proposal overview](https://portal.r2docuo.com/alastria/document?L3110FC15F) and [this technical presentation](https://portal.r2docuo.com/alastria/document?L097EBB43D).

To get into the model details, we suggest to read [Alastria ID flows](https://github.com/alastria/alastria-identity/wiki/Alastria-ID-flows) defining Alastria ID related actions, before going deep in all the information, code, test, etc. available on the GitHub. You can also find the specification of the [objects](https://github.com/alastria/alastria-identity/wiki/Alastria-DID-Method-Specification-(Quorum-version)) and [artifacts](https://github.com/alastria/alastria-identity/wiki/Artifacts-and-User-Stories-Definitions) Both technical schemas are published in https://alastria.github.io/identity/credentials/v1 and https://alastria.github.io/identity/artifacts/v1


### Alastria DID Method Specification
The Alastria DID Method Specification document describes the Alastria DID Scheme and the Alastria DID Document.
It also includes the format for Alastria Attestations and Claim Presentations in the current Alastria T network, based on GoQuorum.

[Alastria DID Method Specification - Quorum](https://github.com/alastria/alastria-identity/wiki/Alastria-DID-Method-Specification-(Quorum-version))

## GitHub Repositories
The Alastria Identity project has different a layer architecture. The code is divided in different repositories.


![Alastria Identity Architecture](https://github.com/alastria/alastria-identity/blob/develop/docs/img/architecture.jpg)


|Repository | URL | What it is |  
|:--- |:--- |:--- |
| alastria-wallet     |https://github.com/alastria/alastria-wallet | IONIC application for final users to manage identity and credentials|  
| alastria-identity     |https://github.com/alastria/alastria-identity     |Smart Contracts in Solidity| 
| alastria-identity-lib    |https://github.com/alastria/alastria-identity-lib |Typescript Library to easily interact with the alastria-identity smart contracts|
| alastria-identity-example |https://github.com/alastria/alastria-identity-example| Example of how to interact with the libraries from alastria-identity-lib|
| alastria-identity-entity |https://github.com/alastria/alastria-identity-entity| Example of Entity in Alastria|
| alastria-JSON-objects |https://github.com/alastria/alastria-identity-JSON-objects| Alastria Model Objects and Artifacts|
| alastriaID-truffle-contracts | https://github.com/alastria/temp-alastriaID-truffle-contracts | Alastria Smart Contracts |


## User Experience
To deepen in the customer journeys go to [User Experience](https://github.com/alastria/alastria-identity/wiki/User-Experience).

[Dropbox](https://www.dropbox.com/sh/8rhip3ceqw0fzyx/AABy21TnYzB65P6mnlHx5Bhxa?dl=0) with MP4 and screenshots

[Figma](https://www.figma.com/file/4PFn0dgO6vAd0JPzmEwnHN/AlastriaID?node-id=65%3A37) with editable mocks

## Core Identity Team 
We are a SCRUM team. This is our story mapping and our tools.
[Story Mapping](https://github.com/alastria/alastria-identity/blob/develop/docs/img/1_Alastria%20ID%20equipo%20Scrum-story%20mapping.jpg)

|Tool | What | URL |
|:--- |:---  |:--- |
|Github|User Stories|https://github.com/orgs/alastria/projects/1|
|Slack |Real-Time Chat|https://alastria.slack.com
|Confluence|Mettings  |https://alastria.atlassian.net/wiki/spaces/ALASTRIAID/)

|Tool (legacy) | What | URL |
|:--- |:---  |:--- |
|Trello|Scrum Tasks (Login in tello.com required)|https://trello.com/alastriaidentitycoreteam/home|
|Miro|Scrum Board|https://miro.com/app/board/o9J_kwujtto=/|
|Miro|Screens flows|https://miro.com/app/board/o9J_kxVFofw=/|
|Miro|Story Mapping|https://miro.com/app/board/o9J_kxVtJwk=/|

##  AlastriaID - MPV2

AlastriaID MPV1 implementation ends in early 2020, MPV2 implementation has begun, which will feature upgradeable SmartContrats as a core part of the comprehensive solution. The deployment will be deployed out on the "T" network (GoQuorum implementation in Alastria, with more than 200 nodes), and in the near future on the "B" network (implementation of Hyperledger Besu in Alastria) and with an interoperability scheme on other networks DLT (as "H" network of Hyperledger Fabric)

Some utils and standars:
* Eternal Storage Pattern from [OpenZeppelin](https://github.com/OpenZeppelin/openzeppelin-labs/tree/master/upgradeability_using_eternal_storage)
* Adoption of Unit Testing (TO_BE_DEFINED)
* Use of [Truffe](https://www.trufflesuite.com/truffle) with [Ganache](https://www.trufflesuite.com/ganache) from [Truffle Suite](https://www.trufflesuite.com/), a Conensys Company
* Use of [Solidity ^0.5.17$](https://github.com/ethereum/solidity/releases/tag/v0.5.17) (as well-know stable version, close to a TLS release)

## Need Help?
Our identity core team will be happy to listen to you at [slack #identidaddigital](https://github.com/alastria/alastria-node/wiki/HELP)