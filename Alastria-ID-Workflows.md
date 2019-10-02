## Subject Status and Transitions 

A digital identity allows the user/subject to authenticate and present (certified) personal information in order to get a service, those actions require the creation and set-up of a digital identity and the gathering of certified personal information (credentials) from trusted sources.

For pseudonymous single usage, i.e. presenting some information in order to get a service where the Service Provider does not need to record anything and is not going to provide services in a recurrent way an Alastria Id is enough. Consider for example a user presenting a credential entitling to obtain a digital asset (photo, song, etc.) or access to a given place (building, conference center).

When authentication is required or, when recurrent service is going to be provided or when the service provider needs to record the presentation gathered, the Alastria Id could be recorded in order to make easier to provide the service or record interactions with the user.

For Credential Issuance linked to an Alastria Id, the Alastria Id must also be recorded by the entity.

Then to use Alastria Id in front of a given Entity (service Provider or Credential Issuer) the user Alastria Id is likely to be recorded by the entity. When there is another identifier used by the entity to identify internally the same user (Legacy Id), the Alastria ID and the Legacy ID should be linked together.

The different situations which are possible for the relationship between a subject and a given entity (Service Provider or Credential Issuer), depending on whether the user has an Alastria Id, a Legacy Id for that entity and whether the Alastria Id is recorded (and linked to the Legacy Id) by the entity.

All the possible situations are shown in a status table:

|Status |Subject has <br>Alastria ID &nbsp;|Subject has <br>Legacy ID	|Next status <br>(Entity)	|Next status <br>(Other entities)&nbsp; &nbsp;
|:-------------:|:------------:|:----------------:|:------------------:|:------------------------:|
|_A_		|No			|No			|B			|No change	|
|_B_		|No			|Yes			|E 			| A&rightarrow;C<br> OR <br>B&rightarrow;D| 
|_C_		|Yes			|No			|E                      |No change	| 
|_D_		|Yes<br>(unrecorded)	|Yes 			|E			|No change	|
|_E_		|Yes<br>(recorded and linked)|Yes		|No change		|No change	| 

An Alastria Id is ready for recurrent _regular usage_ in front of an entity when in status E: Alastria Id recorded and linked to Legacy Id when required. Most entities currently identify users internally with a Legacy Id, we expect that Alastria Id can play that role in the future removing the need for a different Legacy Id at least for new users. 

## User Stories (US)

### 1. Alastria ID Creation (US-1.x)
Based on the previous status table, there are different User Stories related to the Alastria ID Creation, in order to reach **status E**, depending current subject/situation.

|| User Story |Transition |Required Steps| UML Sequence Diagram|Actions and Objects Definition|
|:-:|:---------:|:---------:|:--------------------------|:--:|:--:|
|US-1.1 &nbsp;| Legacy Onboarding| A&rightarrow;B|1. Legacy Onboarding| - |-|
|US-1.2|Alastria ID Creation|B&rightarrow;E|1. Legacy Authentication<br> 2. Wallet Download<br> 3. Key Pair Generation (Wallet) <br> 4. Alastria ID Generation <br> 5. Linking Alastria ID with Legacy ID|[Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/US-1.2%20Alastria%20ID%20Creation.png)|[Link](https://github.com/alastria/alastria-identity/wiki/Actions-and-Objects-Definition#us-12-alastria-id-creation)|
|US-1.3|Legacy Onboarding with Alastria ID|C&rightarrow;E|1. Alastria ID Authentication <br> 2. Presentation + [Legacy onboarding] <br> 3. Linking Alastria ID with Legacy ID|[Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/US-1.3%20Legacy%20Onboarding%20with%20Alastria%20ID.png)|-|
|US-1.4|Alastria ID & Legacy ID Linking|D&rightarrow;E|1. Legacy Authentication<br> 2. Alastria ID Authentication <br> 3. Linking Alastria ID with Legacy Id|[Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/Linkage.PNG)| -|

### 2. Alastria ID regular usage (US-2.x)
The subject must **always** be in **status E** having both, Alastria ID and linked Legacy Id.

||| User Story | UML Sequence Diagram|
|:-|:-|:---------| :--|
|US-2.1 Alastria ID Authentication|US-2.1| Alastria ID Authentication| [Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/US-2.1%20Alastria%20ID%20Authentication.png)|
|US-2.2 Alastria ID Credentials|US-2.2.1|Credential Issuance|  [Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/US-2.2%20Alastria%20ID%20Credential%20Issuance.png)|
||US-2.2.2|Credential Revocation |[Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/US-2.3%20Alastria%20ID%20Credential%20Revocation.png)|
||US-2.2.3|Credential Query Status|[Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/US-2.6%20Alastria%20ID%20Credential%20Query%20Status.png)|
||US-2.2.4|Expiring Credential | _Out of MVP scope_|
|US-2.3 Alastria ID Presentations|US-2.3.1| Present Presentation |[Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/US-2.4%20Alastria%20ID%20Present%20Presentation.png)|
||US-2.3.2|Withdraw Presentation |[Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/US-2.5%20Alastria%20ID%20Withdraw%20Presentation.png)|
||US-2.3.3|Presentation Query Status |[Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/US-2.7%20Alastria%20ID%20Presentation%20Query%20Status.png)|
||US-2.3.4|Expiring Presentation | _Out of MVP scope_|

### 3. Alastria ID recovery (US-3.x)
_Out of MVP scope_

### 4. Alastria ID end of life(US-4.x)
_Out of MVP scope_