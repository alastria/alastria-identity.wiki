<!-- TOC -->autoauto- [1. Introduction](#1-introduction)auto- [2. DID Method Specification for Alastria](#2-did-method-specification-for-alastria)auto    - [2.1. Alastria DID Scheme](#21-alastria-did-scheme)auto    - [2.2. Alastria DID Document specification](#22-alastria-did-document-specification)auto        - [2.2.1. A simple DID document](#221-a-simple-did-document)auto        - [2.2.2. DID Document Context](#222-did-document-context)auto        - [2.2.3. Public keys](#223-public-keys)auto        - [2.2.4. A complete example of an Alastria DID Document](#224-a-complete-example-of-an-alastria-did-document)auto        - [2.2.5. DID Document resolution: from DID to a DID Document](#225-did-document-resolution-from-did-to-a-did-document)auto- [3. Attestations (aka Credentials in VCWG)](#3-attestations-aka-credentials-in-vcwg)auto    - [3.1. Attestation Header](#31-attestation-header)auto    - [3.2. Attestation Payload](#32-attestation-payload)auto    - [3.3. Attestation Signature](#33-attestation-signature)auto- [4. Claims Presentation (aka Presentation in the VCWG)](#4-claims-presentation-aka-presentation-in-the-vcwg)auto    - [4.1. Claims Presentation Header](#41-claims-presentation-header)auto    - [4.2. Claims Presentation Payload](#42-claims-presentation-payload)auto    - [4.3. Claims Presentation Signature](#43-claims-presentation-signature)auto- [5. Presentation Request](#5-presentation-request)auto    - [5.1. Presentation Request Header](#51-presentation-request-header)auto    - [5.2. Presentation Request Payload](#52-presentation-request-payload)auto    - [5.3. Presentation Request Signature](#53-presentation-request-signature)autoauto<!-- /TOC -->

# 1. Introduction

This document is divided in two parts:

* The first one defines the Alastria DID Method Specification, describing the Alastria DID Scheme and the Alastria DID Document.

* The second part describes the format for Alastria Attestations and Claim Presentations in the current Alastria Testnet, based on [Quorum](https://github.com/jpmorganchase/quorum).

The objective of this document is to be aligned with the work on Decentralized IDs (DIDs) and Verifiable Credentials being carried out by the [Verifiable Claims Working Group](https://www.w3.org/2017/vc/WG/). However those specs are still evolving, so this document deviates in some areas, most notably the terminology for Attestations and Claim Presentations (Credentials and Presentations respectively in the working group).

In addition, the representation format used in this version of the specification is based on JWT. The base format used in the currently evolving W3C DID specifications is JSON-LD, however as mentioned before the specs are still too immature to be adopted. As they evolve, this specification will be adapted and include that representation format.

# 2. DID Method Specification for Alastria

This is a DID method specification that conforms (with some caveats mentioned explicitly in the text below) to the requirements specified in the [DID specification](https://w3c-ccg.github.io/did-spec/) currently published by the W3C Credentials Community Group. For more information about DIDs and DID method specifications, please see the [DID Primer](https://github.com/WebOfTrustInfo/rebooting-the-web-of-trust-fall2017/blob/master/topics-and-advance-readings/did-primer.md).

Alastria is technology-agnostic, and the first implementation of the blockchain network is using Quorum. However, it is envisioned that more technologies are going to be used in parallel (like [Hyperledger Fabric](https://github.com/hyperledger/fabric)), so the requirement is to define an identification system that is as interoperable as possible across blockchain implementations.

As described in the [DID specification](https://w3c-ccg.github.io/did-spec/),

> "A DID MUST be persistent and immutable, i.e., bound to an entity once and never changed (forever). **Ideally a DID would be a completely abstract decentralized identifier (like a UUID) that could be bound to multiple underlying distributed ledgers or networks over time**, thus maintaining its persistence independent of any particular ledger or network. However registering the same identifier on multiple ledgers or networks introduces extremely hard entityship and start-of-authority (SOA) problems. It also greatly increases implementation complexity for developers.
>
> To avoid these issues, it is RECOMMENDED that DID method specifications only produce DIDs and DID methods bound to strong, stable ledgers or networks capable of making the highest level of commitment to persistence of the DID and DID method over time.
>
> NOTE: Although not included in this version, **future versions of this specification may support a DID Document equivID property to establish verifiable equivalence relations between DID records representing the same identifier** owner on multiple ledgers or networks. Such equivalence relations can produce the practical equivalent of a single persistent abstract DID."

The approach in Alastria is twofold:

1. On one hand, the Alastria DID format includes the type of network in the DID so resolvers can use this to access the proper network for DID document resolution.

2. On the other hand, Alastria will include an early implementation of the suggested "**equivID**" property, as soon as there is another blockchain network.

## 2.1. Alastria DID Scheme

Alastria DIDs have the following format:

```
did                = "did:ala:" network ":" specific-idstring

network            = ("quor" / "fabr") ":" net-id

specific-idstring  = depends on the network, see below
```

The components specific to the Alastria DID are the following:

* **"ala"**: specifies that this is a DID for Alastria.

* **network**: specifies the underlying technology for the specific Alastria network. The mechanisms and algorithms used to resolve and manage DID documents can be very different across technologies, so this component tells application developers what algorithm to use for a given DID instance. The current value for this component is "**quor**" for the Quorum-based networks, but it is expected that a network using “**fabr**” will be added soon. Other values will be added as Alastria.ID is implemented on top of other technologies.

* **net-id**: defines the specific Alastria blockchain network instance. Currently the only value accepted is "**testnet1**".

Example DIDs can be:

For the current testnet based on Quorum:

**_"did:ala:quor:testnet1:QmeeasCZ9bjLbXhwFd7Fidz6CBziJQJpcUueBJ7d7csxhb"_**

For a possible Hyperledger Fabric testnet:

**_"did:ala:fabr:testnet5:QmeeasCZ9bjLbXhwFd7Fidz6CBziJQJpcUueBJ7d7csxhb"_**

For the current Quorum Testnet, "*specific-idstring*" is the **Ethereum address of the Proxy Contract representing the Alastria.ID of the entity**, as specified in the Alastria.ID specification documents. For the future Fabric network, it is still under definition.

The next sections describe the DID Method Specification for the current Quorum implementation.

## 2.2. Alastria DID Document specification

If we think of a DID as the index key in a key-value pair, then the DID Document is the value to which the index key points. The combination of a DID and its associated DID Document forms the root record for a decentralized identifier.

A DID Document is a single JSON object conforming to [RFC7159](https://tools.ietf.org/html/rfc7159). In Alastria, the instance of the DID Document associated to a specific DID does not have to exist in a physical storage system, but it is in reality "virtual". This means that given a DID, there is a procedure to construct a DID Document with all the information related to the associated basic Alastria.ID as per the [DID specification](https://w3c-ccg.github.io/did-spec/). The DID Document does not contain any information related to the attestations or claim presentations associated to the ID.

### 2.2.1. A simple DID document

A simple DID document has the following structure:

```javascript
{
  "@context": "https://w3id.org/did/v1",
  "id": "did:ala:quor:testnet1:QmeeasCZ9jLbX...ueBJ7d7csxhb",
  "publicKey": [{ ... }],
  "authentication": [{ ... }],
  "service": [{ ... }]
}
```


For the moment, in Alastria we will not use the "**authentication**" and “**service**” sections.

### 2.2.2. DID Document Context

As per the  [DID specification](https://w3c-ccg.github.io/did-spec/), Alastria will use the context defined here: [https://w3id.org/did/v1](https://w3id.org/did/v1):

```javascript
"@context": "https://w3id.org/did/v1"
```

### 2.2.3. Public keys

The keys associated to the Alastria.ID in the Quorum implementation have to be generated according to the Ethereum specifications. In the current version of the DID specification "[Decentralized Identifiers (DIDs) v0.11](https://w3c-ccg.github.io/did-spec/)" such keys are not yet supported, so we have to define a new key type.

The suggested name is "**_EcdsaKoblitzPublicKey_**" given that Bitcoin and Ethereum use the Koblitz Elliptic Curve, also known as *secp256k1*. This is also consistent with the upcoming definition of a new Signature Suite in the Verifiable Credentials Data Model, called “**_EcdsaKoblitzSignature2016_**”.

An example publicKey entry in the DID Document, with a single key, could be:

```javascript
...
"publicKey": [{
    "id": "did:ala:quor:testnet1:QmeeasCZ9jLbX...ueBJ7d7csxhb#keys-1",
    "type": ["CryptographicKey", "EcdsaKoblitzPublicKey"],
    "curve": "secp256k1",
    "expires": "2019-06-11T22:07:10Z",
    "publicKeyHex": "04f42987b7faee8b95e2c3a3345224f00e00dfc67ba88266b35efd6fc481e162b7f3471617b2433cdc74d04c81ef6db911ca416efa296cd2c4962e35d804560104"
}],
...
```

The "id" of the “publicKey” has two components:

1. "**did:ala:quor:testnet1:QmeeasCZ9jLbX...ueBJ7d7csxhb**" is the DID for the owner of the key, which is the DID subject.

2. "**#keys-1**" is a URI fragment which specifies the specific key from the DID subject. For the moment, an Alastria.ID has only one key, but this is the generic mechanism in the DID specification to identify several keys for several purposes. In order to achieve forward compatibility, it is recommended to use a URI fragment to identify the key, even though currently is not strictly necessary.

### 2.2.4. A complete example of an Alastria DID Document

```javascript
{
  "@context": "https://w3id.org/did/v1",
  "id": "did:ala:quor:testnet1:QmeeasCZ9jLbX...ueBJ7d7csxhb",
  "publicKey": [{
    "id": "did:ala:quor:testnet1:QmeeasCZ9jLbX...ueBJ7d7csxhb#keys-1",
    "type": ["CryptographicKey", "EcdsaKoblitzPublicKey"],
    "curve": "secp256k1",
    "expires": "2019-06-11T22:07:10Z",
    "publicKeyHex": "04f42987b7faee8b95e2c3a3345224f00e00dfc67ba88266b35efd6fc481e162b7f3471617b2433cdc74d04c81ef6db911ca416efa296cd2c4962e35d804560104"
  }],
}
```


### 2.2.5. DID Document resolution: from DID to a DID Document

The DID Document resolution process describes how to obtain the DID Document associated to a given DID.

In Alastria, the process is basically the following:

1. From the DID, determine the type of network (Quorum or Fabric), and the specific instance (Testnet1, for example).

2. Use the DID to obtain the associated public key using the "**AlastriaPublicKeyRegistry**" Smart Contract.

3. Create the DID Document.

# 3. Attestations (aka Credentials in VCWG)

We are going to align as much as possible with the work being carried out by the [Verifiable Claims Working Group](https://www.w3.org/2017/vc/WG/). However, the definitions are not yet complete and are subject to change. In addition, Alastria may have some requirements not yet addressed by the current version of the Verifiable Credential data model (eg. the [eIDAS](https://en.wikipedia.org/wiki/EIDAS) assurance level).

Additionally, in order to make credentials easily manageable in Alastria, we are going to represent the credentials in [JSON Web Token](https://tools.ietf.org/html/rfc7519) format. This means that there are going to be some deviations from the format currently being used in the Verifiable Claims Working Group. It is expected that these deviations will be reduced and hopefully eliminated as the VCWG standard matures enough.

As mentioned above, we will use the JSON Web Token format to represent a verifiable claim (Attestation). A JWT token consists of three parts: Header, Payload and Signature.

## 3.1. Attestation Header

The header part defines the type of the format (always "JWT"), the signature scheme employed and the id of the public key used to verify the signature.

```javascript
{
    "alg": "ES256K",
    "typ": "JWT",
    "kid": "did:ala:quor:testnet1:QmeeasCZ9jLbX...ueBJ7d7csxhb#keys-1",
}
```

A list of defined "**alg**" values can be found in the IANA [JSON Web Signature and Encryption Algorithms (JWA)](https://tools.ietf.org/html/rfc7518) registry.

However, the currently defined schemes are not compatible with Ethereum keys and signature procedures. The most similar one would be the "**ES256**", which is a signature suite that uses the elliptic curve defined by NIST P-256, aka *secp256r1* or *prime256v1*. In contrast, Bitcoin and Ethereum use the *secp256k1* curve.

There is however an [IETF draft proposal](https://tools.ietf.org/html/draft-jones-webauthn-secp256k1-00) to include a signature scheme using the *secp256k1* curve, and this is the recommended signature scheme to use in the Alastria claims represented as JWT tokens.

The proposed signature name (already registered in IANA) is "**ES256K**" which is the name used in the example header above.

The "**kid**" (key ID) parameter indicates which key was used to secure (digitally sign) the JWT. In Alastria, the value of the “kid” is the DID reference of the public key as it appears in the DID Document associated to the Alastria.ID of the issuer of the Attestation.

## 3.2. Attestation Payload

The attestation data and metadata is encoded as a JSON object that is used as the payload of the JWT.

For some fields of the JWT payload, their names are different than the ones being defined in the [DID specification](https://w3c-ccg.github.io/did-spec/). Given that we are using the JWT format, we think it is better to align with the JWT specification to improve interoperability with current tools and systems, so we will use the registered claim names in the [JWT spec](https://tools.ietf.org/html/rfc7519).

An example payload for an attestation of the name of a natural person is the following:

```javascript
{
  "@context": "https://w3id.org/credentials/v1",
  "jti": "https://www.metrovacesa.com/alastria/credentials/3732",
  "iss": "did:alastria:quorum:testnet1:QmeeasCZ9jLbX...ueBJ7d7csxhb",
  "sub": "did:alastria:quorum:testnet1:QmeeasCZ9jLbX...ueBJ7d7csxhb",
  "iat": 1525465044,
  "exp": 1530735444,
  "nbf": 1525465044,
  "attestation": {
    "@context": "JWT",
    "levelOfAssurance": "Basic",
    "name": "Perico Perez",
    "given_name": "Perico",
    "family_name": "Perez",
  },
}
```

The following is a brief description of the fields in the example Attestation:

* **"@context"**: Points to the Attestation context. All attestations have this first-level @context value. There is another “@context” attribute inside the “**attestation**” object, specifying the semantic of the attestation attributes.

* **"jti"** (JWT ID, or “id” in the VC spec): This is the identification of this specific attestation (it is NOT the identifier of the holder or of any other actor). The requirement is that it is a unique identifier for all possible attestations.

    The identifier value MUST be assigned in a manner that ensures that there is a negligible probability that the same value will be accidentally assigned to a different credential. Collisions MUST be prevented among values produced by different issuers. It could be a simple hash (making sure to include some fields which are unique globally, like a nonce), or it could be formatted as an URI, but not necessarily storing the actual credential data at that URI (to take care of data privacy, as the credential may contain PII or other sensitive data).  

    The "jti" claim can be used to prevent the JWT from being replayed, as mentioned in section 4.1.7 of the [JSON Web Token (JWT)](https://tools.ietf.org/html/rfc7519#section-4.1.7) specification

* **"iss"** (“issuer” in the VC spec): The value of this property is a DID representing the Alastria.ID of the entity that issued the attestation. Dereferencing the DID results in a document containing machine-readable information about the issuer that may be used to verify the information expressed in the attestation.

* **"sub"**: The DID representing the Alastria.ID of the subject to which the attestation refers to.

* **"iat"** (Issued at): Identifies the time at which the JWT (that is, the attestation) was issued. This field can be used to determine the age of the Attestation.  Its value MUST be a number containing a NumericDate value.

    A **NumericDate** value is a JSON numeric value representing the number of seconds from 1970-01-01T00:00:00Z UTC until the specified UTC date/time, ignoring leap seconds. This is equivalent to the IEEE Std 1003.1,  2013 Edition [POSIX.1] definition "Seconds Since the Epoch", in which each day is accounted for by exactly 86400 seconds, other than that non-integer values can be represented.  See RFC 3339 [RFC3339] for details regarding date/times in general and UTC in particular.

* **"exp"** (Expiration time): The "exp" (expiration time) field identifies the expiration time on or after which the JWT (attestation) MUST NOT be accepted for processing.  The processing of the "exp" field requires that the current date/time MUST be before the expiration date/time listed in the "exp" field.

    Implementers MAY provide for some small leeway, usually no more than a few minutes, to account for clock skew.  Its value MUST be a number containing a NumericDate value.

* "**nbf**" (Not Before): The "nbf" (not before) field identifies the time before which the JWT (attestation) MUST NOT be accepted for processing. The processing of the "nbf" field requires that the current date/time MUST be after or equal to the not-before date/time listed in the "nbf" field. Implementers MAY provide for some small leeway, usually no more than a few minutes, to account for clock skew.  Its value MUST be a number containing a NumericDate value.

* **"attestation"**: It is the structure that contains the actual attestation data.

    * **"@context"**: In the example we are using the implicit “**JWT**” context, which means that the claim names are the ones registered in the [IANA JSON Web Token Claims registry](https://www.iana.org/assignments/jwt/jwt.xhtml). Some of the registered claims are: “name”, “given-name”, “family_name”, “email”, “email_verified”, “phone_number”, “address”.

        Given that the Alastria Attestation specification adopts very closely the JWT representation, it makes sense to recommend to use the existing JWT claim names if possible.

        In this way, we improve interoperability with applications or libraries that already understand the JWT registered claims.

        For other contexts (eg. schema.org), its use is described in the [JSON-LD specification](https://www.w3.org/TR/json-ld/).

    * **"levelOfAssurance"**: Corresponds to the eIDAS assurance levels (“Low”, “Substantial”, “High”), plus an additional lower level “Self” for self-asserted data. The actual level depends on the entity making the attestation and the process used by the entity to verify the attribute.

    * The rest of the fields correspond to the standard claim names in JWT.

In order to improve the granularity available to subjects when presenting attestations to service providers, it is recommended that attestations be generated without aggregating several attributes in the same attestation. In this way, the subject will have more freedom to select which attestations will be presented to the service provider, and minimize the data exposed and which is not strictly required.

Two more examples of attestations follow, one for the email address and the second for a phone number. They will be used later in the example of presentation of several attestations to a service provider.

Note that "**jti**" fields are different, identifying different attestations.

```javascript
{
  "@context": "https://w3id.org/credentials/v1",
  "jti": "https://www.metrovacesa.com/alastria/credentials/3733",
  "iss": "did:alastria:quorum:testnet1:QmeeasCZ9jLbX...ueBJ7d7csxhb",
  "sub": "did:alastria:quorum:testnet1:QmeeasCZ9jLbX...ueBJ7d7csxhb",
  "iat": 1525465044,
  "exp": 1530735444,
  "nbf": 1525465044,
  "attestation": {
    "@context": "JWT",
    "levelOfAssurance": "Basic",
    "email": "perico.perez@example.com",
    "email_verified": "false",
  },
}
```

```javascript
{
  "@context": "https://w3id.org/credentials/v1",
  "jti": "https://www.metrovacesa.com/alastria/credentials/3734",
  "iss": "did:alastria:quorum:testnet1:QmeeasCZ9jLbX...ueBJ7d7csxhb",
  "sub": "did:alastria:quorum:testnet1:QmeeasCZ9jLbX...ueBJ7d7csxhb",
  "iat": 1525465044,
  "exp": 1530735444,
  "nbf": 1525465044,
  "attestation": {
    "@context": "JWT",
    "levelOfAssurance": "Basic",
    "phone_number": "+34999999999",
    "phone_number_verified": "false",
  },
}
```


## 3.3. Attestation Signature

The signature part is computed according to the JWS specification, without any modification or extension.

# 4. Claims Presentation (aka Presentation in the VCWG)

In Alastria, a Claims Presentation object is a collection of one or more verifiable attestations about the same subject that have been issued by one or multiple issuers. The aggregation of this information typically expresses an aspect of a person, organization, or entity.

As described before, a verifiable attestation is a JWT signed by the issuer of the credential, which means that the data is *base64url* encoded.

The Claims Presentation is also a signed JWT (signed by the subject presenting the claims), containing in its payload the collection of one or more attestations, in addition to some additional data specific to the Claims Presentation.

## 4.1. Claims Presentation Header

The header of a Claims Presentation object has the same structure as the one for verifiable attestations, where the value of the "**kid**" (key ID) parameter is the DID reference of the public key as it appears in the DID Document associated to the Alastria.ID of the presenter (eg. the citizen in many cases).

```javascript
{
    "alg": "ES256K",
    "typ": "JWT",
    "kid": "did:ala:quor:testnet1:QmeeasCZ9jLbX...ueBJ7d7csxhb#keys-1",
}
```


## 4.2. Claims Presentation Payload

Many of the fields in the JWT payload of a Claims Presentation are the same as in a verifiable attestation. We will use an example Claims Presentation to describe the contents.

```javascript
{
  "@context": "https://w3id.org/credentials/v1",
  "jti": "https://www.metrovacesa.com/alastria/credentials/3732",
  "iss": "did:alastria:quorum:testnet1:QmeeasCZ9jLbX...ueBJ7d7csxhb",
  "aud": "did:alastria:quorum:testnet1:QmeeasCZ9jLbX...ueBJ7d7csxhb",
  "iat": 1525465044,
  "exp": 1530735444,
  "nbf": 1525465044,
  "proc": "H398sjHd...kldjUYn475n",
  "attestations": [{ ... }],
}
```


The following is a brief description of the fields in the example Claims Presentation:

* **"@context"**: Points to the same context as for attestations.

* **"jti"** (JWT ID, or “id” in the VC spec): This is the identification of this specific Claims Presentation instance (it is NOT the identifier of the holder or of any other actor). The same requirements for uniqueness apply as for the “**jti**” field of attestations.

* **"iss"** (Issuer): The value of this property is a DID representing the Alastria.ID of the entity that issued the Claims Presentation (normally the citizen). Dereferencing the DID results in a document containing machine-readable information about the issuer that may be used to verify the information expressed in the Claims Presentation.

* **"aud"** (Audience): The "aud" (audience) field identifies the recipients that the JWT is intended for. Each principal intended to process the JWT MUST identify itself with a value in the audience field. In Alastria, the value of “aud” is the DID representing the Alastria.ID of the entity receiving the Claims Presentation.

* **"iat"** (Issued at): Identifies the time at which the JWT (that is, the Claims Presentation) was issued. This field can be used to determine the age of the Claims Presentation.  Its value MUST be a number containing a NumericDate value.

* **"exp"** (Expiration time): The "exp" (expiration time) field identifies the expiration time on or after which the JWT (Claims Presentation) MUST NOT be accepted for processing.  The processing of the "exp" field requires that the current date/time MUST be before the expiration date/time listed in the "exp" field.

    Implementers MAY provide for some small leeway, usually no more than a few minutes, to account for clock skew.  Its value MUST be a number containing a NumericDate value.

* "**nbf**" (Not Before): The "nbf" (not before) field identifies the time before which the JWT (Claims Presentation) MUST NOT be accepted for processing. The processing of the "nbf" field requires that the current date/time MUST be after or equal to the not-before date/time listed in the "nbf" field. Implementers MAY provide for some small leeway, usually no more than a few minutes, to account for clock skew.  Its value MUST be a number containing a NumericDate value.

* "**proc**" (Process Hash): The hash of an external document describing the intended purpose of the data that the service provider is receiving. This hash links the Claims Presentation to a specific Business Process Name & Description.

* **"attestations"**: An array of verifiable attestations. Please note that each verifiable attestation is base64url encoded.

## 4.3. Claims Presentation Signature

The signature part is computed according to the JWS specification, without any modification or extension.

# 5. Presentation Request

In Alastria, a Presentation Request object is a collection of one or more data items which are required from a service provider.
The entity receiving the Presentation Request (normally the subject) use it to create an appropriate Claims Presentation object that satisfies the requirements from the service provider.

The Presentation Request is a signed JWT (signed by the entity sending the request), containing in its payload the collection of one or more data items and the required LoA.

## 5.1. Presentation Request Header

The header of a Presentation Request object has the same structure as the other objects described before in this document, where the value of the "**kid**" (key ID) parameter is the DID reference of the public key as it appears in the DID Document associated to the Alastria.ID of the entity sending the Presentation Request (normally the service provider).

```javascript
{
    "alg": "ES256K",
    "typ": "JWT",
    "kid": "did:ala:quor:testnet1:QmeeasCZ9jLbX...ueBJ7d7csxhb#keys-1",
}
```


## 5.2. Presentation Request Payload

The Presentation Request data and metadata is encoded as a JSON object that is used as the payload of the JWT.

We are going to use an example payload for a Presentation Request to explain its format:

```javascript
{
  "@context": "https://w3id.org/credentials/v1",
  "jti": "https://www.metrovacesa.com/alastria/presentationrequest/7864",
  "iss": "did:alastria:quorum:testnet1:QmeeasCZ9jLbX...ueBJ7d7csxhb",
  "iat": 1525465044,
  "exp": 1530735444,
  "nbf": 1525465044,
  "data": [
    {
      "@context": "JWT",
      "levelOfAssurance": "High",
      "required": true,
      "field_name": "name",
    },
    {
      "@context": "JWT",
      "levelOfAssurance": "High",
      "required": true,
      "field_name": "email",
    }
  ],
}
```


The following is a brief description of the fields in the example Presentation Request:

* **"@context"**: Points to the Presentation Request context. All Presentation Requests have this first-level @context value. There is another “@context” attribute inside each element of the “**fields**” array, specifying the semantic of the required field.

* **"jti"** (JWT ID, or “id” in the VC spec): This is the identification of this specific Presentation Request (it is NOT the identifier of the holder or of any other actor). The requirement is that it is a unique identifier for all possible Presentation Requests. In this example it is formatted as an URL, but it could be any unique identifier:

    The identifier value MUST be assigned in a manner that ensures that there is a negligible probability that the same value will be accidentally assigned to a different Presentation Request. Collisions MUST be prevented among values produced by different issuers. It could be a simple hash (making sure to include some fields which are unique globally, like a nonce), or it could be formatted as an URI).  

    The "jti" claim can be used to prevent the JWT from being replayed, as mentioned in section 4.1.7 of the [JSON Web Token (JWT)](https://tools.ietf.org/html/rfc7519#section-4.1.7) specification.

* **"iss"** (“issuer” in the VC spec): The value of this property is a DID representing the Alastria.ID of the entity that sent the Presentation Request. Dereferencing the DID results in a document containing machine-readable information about the requester that may be used to verify the information expressed in the Presentation Request.

* **"iat"** (Issued at): Identifies the time at which the JWT (that is, the Presentation Request) was issued. This field can be used to determine the age of the Presentation Request.  Its value MUST be a number containing a NumericDate value.

    A **NumericDate** value is a JSON numeric value representing the number of seconds from 1970-01-01T00:00:00Z UTC until the specified UTC date/time, ignoring leap seconds. This is equivalent to the IEEE Std 1003.1,  2013 Edition [POSIX.1] definition "Seconds Since the Epoch", in which each day is accounted for by exactly 86400 seconds, other than that non-integer values can be represented.  See RFC 3339 [RFC3339] for details regarding date/times in general and UTC in particular.

* **"exp"** (Expiration time): The "exp" (expiration time) field identifies the expiration time on or after which the JWT (Presentation Request) MUST NOT be accepted for processing.  The processing of the "exp" field requires that the current date/time MUST be before the expiration date/time listed in the "exp" field.

    Implementers MAY provide for some small leeway, usually no more than a few minutes, to account for clock skew.  Its value MUST be a number containing a NumericDate value.

* **"data"**: It is the structure (JSON Array) that contains the actual Presentation Request data items. Each item in the array specifies a different field:

    * **"@context"**: In the example we are using the implicit “**JWT**” context, which means that the claim names are the ones registered in the [IANA JSON Web Token Claims registry](https://www.iana.org/assignments/jwt/jwt.xhtml). Some of the registered claims are: “name”, “given-name”, “family_name”, “email”, “email_verified”, “phone_number”, “address”.

        Given that the Alastria Attestation specification adopts very closely the JWT representation, it makes sense to recommend to use the existing JWT claim names if possible.

        In this way, we improve interoperability with applications or libraries that already understand the JWT registered claims.

        For other contexts (eg. schema.org), its use is described in the [JSON-LD specification](https://www.w3.org/TR/json-ld/).

    * **"levelOfAssurance"**: Corresponds to the eIDAS assurance levels (“Low”, “Substantial”, “High”), plus an additional lower level “Self” for self-asserted data. It specifies the minimum LoA for the data field which is required by the entity sending the Presentation Request.

    * **required**: Its value specifies if the field is compulsory (true) or optional (false).

    * **field_name**: The name of the required field, as defined in the ontology specified in **@context**.


## 5.3. Presentation Request Signature

The signature part is computed according to the JWS specification, without any modification or extension.
