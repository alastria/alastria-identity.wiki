## Subject Status and Transitions 
|Status |Alastria ID &nbsp;|Legacy ID	|Next status <br>(Entity)	|Next status <br>(Other entities)&nbsp; &nbsp;
| :---------:|:---------:|:--------------------:|:---------:|:------------------------:|
|_A_		|No			|No			|B						|No change			|
|_B_		|No			|Yes			|E 			| A&rightarrow;C<br> OR <br>B&rightarrow;D		| 
|_C_		|Yes			|No			|E                      | No change| 
|_D_		|Yes			| Yes <br>(not linked)|E				|No change			|
|_E_			|Yes			|Yes<br>(already linked)|No change	|No change			| 

## User Stories (US)
### 1. Alastria ID Creation & Registration (US-1.x)
|| User Story |Transition |Required Steps| UML Sequence Diagram|
|:-|:---------|:---------:|:-------------|:--|
|US-1.1| Legacy Onboarding| A&rightarrow;B|1. Legacy Onboarding| - |
|US-1.2|Alastria Identity Creation|B&rightarrow;E|1. Identity Creation <br> 2. Legacy Authentication<br> 3. Wallet Download<br> 4. Key Par Generation (Wallet) <br> 5. Alastria ID Generation <br> 6. Linking Alastria ID-Legacy ID|[Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/AlastriaIdGeneration.PNG)|
|US-1.3|Legacy Onboarding with Alastria ID|C&rightarrow;E|1. Alastria ID Authentication Presentation <br> 2. [Legacy onboarding] <br> 3. Linking Alastria ID-Legacy ID|-|
|US-1.4|Alastria ID & Legacy ID Linking|D&rightarrow;E|1. Legacy Authentication<br> 2. Alastria ID Authentication <br> 3. Linking Alastria ID-Legacy Id|[Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/Linkage.PNG)|

### 2. Alastria ID regular usage (US-2.x)
The subject must **always** be in status _E_.

|| User Story |Required Steps| UML Sequence Diagram|
|:-|:---------|:-------------| :--|
|US-2.1|Alastria ID Authentication| | [Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/DID%20Authentication.PNG)|
|US-2.2|Alastria ID Credential Issuance|   |[Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/Credentials.PNG)|
|US-2.3|Alastria ID Credential Revocation | |-|
|US-2.4|Alastria ID Present Presentation | |[Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/Presentation.PNG)|
|US-2.5|Alastria ID Delete Presentation | |-|