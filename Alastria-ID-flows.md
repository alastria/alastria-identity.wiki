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

|| User Story |Transition |Required Steps| UML Sequence Diagram|Detail|
|:-:|:--:|:--:|:------------------------------|:--:|:--:|
|US-1.1| Legacy Onboarding| A&rightarrow;B|1. Legacy Onboarding| - |-|
|US-1.2|Alastria ID Creation|B&rightarrow;E|1. Legacy Authentication<br> 2. Wallet Download<br> 3. Key Pair Generation (Wallet) <br> 4. Alastria ID Generation <br> 5. Linking Alastria ID with Legacy ID|[Link](https://github.com/alastria/alastria-identity/blob/master/docs/img/US-1.2%20Alastria%20ID%20Creation.png)|[Link](https://github.com/alastria/alastria-identity/wiki/Artifacts-and-User-Stories-Definitions#us-12-alastria-id-creation)|
|US-1.3|Onboarding<br>with<br>Alastria ID|C&rightarrow;E|1. Alastria ID Authentication <br> 2. Presentation + [Legacy onboarding] <br> 3. Linking Alastria ID with Legacy ID|[Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/US-1.3%20Legacy%20Onboarding%20with%20Alastria%20ID.png)|[Link](https://github.com/alastria/alastria-identity/wiki/Artifacts-and-User-Stories-Definitions#us-13-legacy-onboarding-with-alastria-id)|
|US-1.4.1|Alastria Id Registration<br>& Legacy Id Linking|D&rightarrow;E|1. Alastria ID Authentication <br> 2. Legacy Authentication<br> 3. Linking Alastria ID with Legacy Id|[Link](https://github.com/alastria/alastria-identity/blob/master/docs/img/US-1.4.1%20Alastria%20ID%20%26%20Legacy%20ID%20Linking.png)|[Link](https://github.com/alastria/alastria-identity/wiki/Artifacts-and-User-Stories-Definitions#us-141-alastria-id--legacy-id-linking)|
|US-1.4.2|Alastria Id Registration<br>& Legacy Id Linking|D&rightarrow;E|1. Legacy Authentication<br> 2. Alastria ID Authentication <br> 3. Linking Alastria ID with Legacy Id|[Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/US-1.4.2%20Alastria%20ID%20%26%20Legacy%20ID%20Linking.png)|[Link](https://github.com/alastria/alastria-identity/wiki/Artifacts-and-User-Stories-Definitions#us-142-legacy-id--alastria-id-linking)|


### 2. Alastria ID regular usage (US-2.x)
The subject must **always** be in **status E** having both, Alastria ID and linked Legacy Id.

||| User Story | UML Sequence Diagram|Detail|
|:-|:-|:---------| :--|:--:|
|US-2.1 Alastria ID Authentication|US-2.1.1| Alastria ID Authentication| [Link](https://github.com/alastria/alastria-identity/blob/master/docs/img/US-2.1.1%20Alastria%20ID%20Authentication.png)|[Link](https://github.com/alastria/alastria-identity/wiki/Artifacts-and-User-Stories-Definitions#us-211-alastria-id-authentication)|
|US-2.2 Alastria ID Credentials|US-2.2.1|Credential Issuance|  [Link](https://github.com/alastria/alastria-identity/blob/master/docs/img/US-2.2.1%20Credential%20Issuance.png)|[Link](https://github.com/alastria/alastria-identity/wiki/Artifacts-and-User-Stories-Definitions#us-221-credential-issuance)|
||US-2.2.2|Credential Revocation |[Link](https://github.com/alastria/alastria-identity/blob/master/docs/img/US-2.2.2%20Credential%20Revocation.png)|[Link](https://github.com/alastria/alastria-identity/wiki/Artifacts-and-User-Stories-Definitions#us-222-credential-revocation)|
||US-2.2.3|Credential Query Status|[Link](https://github.com/alastria/alastria-identity/blob/master/docs/img/US-2.2.3%20Credential%20Query%20Status.png)|[Link](https://github.com/alastria/alastria-identity/wiki/Artifacts-and-User-Stories-Definitions#us-223-credential-query-status)|
||US-2.2.4|Expiring Credential | _Out of MVP scope_|
||US-2.2.5|Credential Request |[Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/US-2.2.5%20%20Alastria%20ID%20Credential%20Request.png)|[Link](https://github.com/alastria/alastria-identity/wiki/Artifacts-and-User-Stories-Definitions#us-225-credential-request)|
|US-2.3 Alastria ID Presentations|US-2.3.1.1| Presentation Request |[Link](https://github.com/alastria/alastria-identity/blob/master/docs/img/US-2.3.1.1%20Presentation%20Request.png)|[Link](https://github.com/alastria/alastria-identity/wiki/Artifacts-and-User-Stories-Definitions#us-2311-presentation-request)|
||US-2.3.1.2|Present Presentation |[Link](https://github.com/alastria/alastria-identity/blob/master/docs/img/US-2.3.1.2%20Present%20Presentation.png)|[Link](https://github.com/alastria/alastria-identity/wiki/Artifacts-and-User-Stories-Definitions#us-2312-present-presentation)|
||US-2.3.2|Withdraw Presentation |[Link](https://github.com/alastria/alastria-identity/blob/master/docs/img/US-2.3.2%20Withdraw%20Presentation.png)|[Link](https://github.com/alastria/alastria-identity/wiki/Artifacts-and-User-Stories-Definitions#us-122-withdraw-presentation)|
||US-2.3.3|Presentation Query Status |[Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/US-2.7%20Alastria%20ID%20Presentation%20Query%20Status.png)|[Link](https://github.com/alastria/alastria-identity/wiki/Artifacts-and-User-Stories-Definitions#us-123-presentation-query-status)|
||US-2.3.4|Expiring Presentation | _Out of MVP scope_|


### 3. Alastria ID recovery (US-3.x)

||| User Story | UML Sequence Diagram|Detail|
|:-|:-|:---------| :--|:--:|
|US-3.1 Alastria ID Identity Recovery |US-3.1| Alastria ID - Identity Recovery | [Link](https://github.com/alastria/alastria-identity/blob/develop/docs/img/US-3.1%20Alastria%20ID%20Identity%20Recovery.png)|[Link](https://github.com/alastria/alastria-identity/wiki/Artifacts-and-User-Stories-Definitions#us-31-identity-recovery)|

### 4. Alastria ID end of life(US-4.x)
_Out of MVP scope_

### 5. Subprocedures

#### 5.1 TinyURL Subprocedure

A TinyURL will be used in those scenarios where the JWT token would be too big to show as a QR code / deeplink. In Alastria this corresponds to the following user stories:

* [2.2.1 Credential Issuance](https://github.com/alastria/alastria-identity/blob/master/docs/img/US-2.2.1%20Credential%20Issuance.png)

* [2.3.1.1 Presentation Request](https://github.com/alastria/alastria-identity/blob/master/docs/img/US-2.3.1.1%20Presentation%20Request.png)

In these cases, the wallet will receive an _Alastria Token (AT)_ from the entity. Once the wallet has verified the AT, it will need to sign and send an Alastria Session (AS) to the specific entity’s endpoint defined by the **CBU parameter inside** the AT. 

Once the entity verifies and validates the AS, it will send the wallet a JSON with the required credentials or presentation request.

([Link to the diagram](https://github.com/alastria/alastria-identity/blob/master/docs/diagrams/alastria_tiny_url_v1.png))
![alastria_tiny_url_v1](https://user-images.githubusercontent.com/55946462/158570392-7f3c1ebd-1d08-4596-9f7c-8dbc29bb8687.png)

The JSON response schema sent by the entity depends on the user story:

* 2.2.1 Credential Issuance:

```javascript
 {
    "verifiableCredential":[
       "eyJ0eXAgs...",
       "eyJ2c3Rga...",
       (…)
    ]
 }
```

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The JSON contains a list of verifiableCredentials. This is defined in [**3.4 Multiple Credentials**](https://github.com/alastria/alastria-identity/wiki/Alastria-DID-Method-Specification/e5c7328b82e566fed6818cfd42ed5d37f6a5a201#34-multiple-credentials)

* 2.3.1.1 Presentation Request:

```javascript
{
   “presentationRequest":[
      "eyJ0eXA...",
      (…)
    ]
}
```

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; The JSON contains the JWT with the presentation request.

# Identity and Private Keys recovery

## Control keys replacement while having current keys

This is a useful option for replacing PrivKeyUser on a timely basis or if the private key is suspicious of not being secure.
Identity Manager is able to change the link between old and new key, registering the key in the registry.

It is necessary to recover all the cyphered information in the user repository and re-cypher using the new public key. If the old Private Key is suspect of leak it is possible to request deletion mark on the associated public key.

## Recovery of lost private and public keys.

There is an initial safekeeping and recovery of the user private and public keys.

Each key will be split in "n" parts (minimum of 3) so the key can be recovered with n-1 parts following Shamir Secret Sharing algorithm. The fragments will be cyphered with the user password and will be shared among n entities for safekeeping. These entities will be selected by the user from a whitelist of identity issuers, o that have issued a certain (to be determined) n credentials of level 2 or 3. In this case the user will be warned if there are less than 3 issuers that fulfil the condition.

### Process

1. Key recovery will be done by the user using a new device with Alastria app installed.
2. Use off-chain legacy user identification, select Alastria key recovery option.
	i. Generate an Alastia Token
	ii. Send Alastria ID to the user and the fragment the SP holds
3. Repeat until recovering n-1 fragments.
4. Using those n-1 fragments Alastria mobile app will ask the user his password to recover and decipher the key pair, setting the in the secure enclave.

At this stage it is recommended to check if the public key matches in the registry. It is also recommended following the previous procedure to replace the lost key with a new one.

## Complete loss of the keys

In case of loss of the private key, the identity manager is able to reset the link between the new key pair and the proxy contract (AlastriaID)

It is possible that this replacement can be made by a set of 3 or more issuers previously selected by the user from the whitelist of issuers. FNMT participation in Alastria may expand to other processes.

This way the identity is recovered but all the credentials are lost if there is no external backup