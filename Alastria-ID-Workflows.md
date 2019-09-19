

## Subject Status and Transitions 

This is an analysis of the different situations which are possible for a subject depending on if he has an Alastria ID or not. There are different cases depending of if the subject has a Legacy ID or not. A Legacy ID is a valid ID on an entity which is part of Alastria consortium.

Here there are all the possible cases shown with a status table.

|Status |Subject has <br>Alastria ID &nbsp;|Subject has <br>Legacy ID	|Next status <br>(Entity)	|Next status <br>(Other entities)&nbsp; &nbsp;
| :---------:|:---------:|:--------------------:|:---------:|:------------------------:|
|_A_		|No			|No			|B						|No change			|
|_B_		|No			|Yes			|E 			| A&rightarrow;C<br> OR <br>B&rightarrow;D		| 
|_C_		|Yes			|No			|E                      | No change| 
|_D_		|Yes			| Yes <br>(not linked)|E				|No change			|
|_E_			|Yes			|Yes<br>(already linked)|No change	|No change			| 

## User Stories (US)

### 1. Alastria ID Creation (US-1.x)
Based on the previous status table, there are different User Stories related to the Alastria ID Creation depending on the situation of the subject.

|| User Story |Transition |Required Steps| UML Sequence Diagram|
|:-|:---------|:---------:|:-------------|:--|
|US-1.1 &nbsp;| Legacy Onboarding| A&rightarrow;B|1. Legacy Onboarding| - |
|US-1.2|Alastria ID Creation|B&rightarrow;E|1. Legacy Authentication<br> 2. Wallet Download<br> 3. Key Par Generation (Wallet) <br> 4. Alastria ID Generation <br> 5. Linking Alastria ID with Legacy ID|[Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/US-1.2%20Alastria%20ID%20Creation.png)|
|US-1.3|Legacy Onboarding with Alastria ID|C&rightarrow;E|1. Alastria ID Authentication <br> 2. Presentation + [Legacy onboarding] <br> 3. Linking Alastria ID with Legacy ID|[Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/US-1.3%20Legacy%20Onboarding%20with%20Alastria%20ID.png)|
|US-1.4|Alastria ID & Legacy ID Linking|D&rightarrow;E|1. Legacy Authentication<br> 2. Alastria ID Authentication <br> 3. Linking Alastria ID with Legacy Id|[Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/Linkage.PNG)| [Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/US-1.4%20Alastria%20ID%20%26%20Legacy%20ID%20Linking.png)|

### 2. Alastria ID regular usage (US-2.x)
The subject must **always** be in status _E_ having both, Alastria ID and Legacy ID.

|| User Story | UML Sequence Diagram|
|:-|:---------| :--|
|US-2.1|Alastria ID Authentication| [Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/US-2.1%20Alastria%20ID%20Authentication.png)|
|US-2.2|Alastria ID Credential Issuance|  [Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/US-2.2%20Alastria%20ID%20Credential%20Issuance.png)|
|US-2.3|Alastria ID Credential Revocation |[Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/US-2.3%20Alastria%20ID%20Credential%20Revocation.png)|
|US-2.4|Alastria ID Present Presentation |[Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/US-2.4%20Alastria%20ID%20Present%20Presentation.png)|
|US-2.5|Alastria ID Withdraw Presentation |[Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/US-2.5%20Alastria%20ID%20Withdraw%20Presentation.png)|
|US-2.6|Alastria ID Credential Query Status|[Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/US-2.6%20Alastria%20ID%20Credential%20Query%20Status.png)|
|US-2.7|Alastria ID Presentation Query Status |[Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/US-2.7%20Alastria%20ID%20Presentation%20Query%20Status.png)|
|US-2.8|Alastria ID Expiring Credential | _Out of MVP scope_|
|US-2.9|Alastria ID Expiring Presentation | _Out of MVP scope_|