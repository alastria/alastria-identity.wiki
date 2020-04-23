On this page you can find the definition of the standard Alastria ID objects, namely Alastria Token(AT), Alastria Session (AS) and Alastria Identity Creation (AIC); and the technicals details of the [Alastria ID Workflows](https://github.com/alastria/alastria-identity/wiki/Alastria-ID-Workflows), including some detailled sequence diagrams. 

Still work in progress.

# 0. Objects Definition

Alastria Objects are currently coded as JWT objects, so following JWT specifications they are structured in three parts:
- Header
- Payload
- Signature

Alastria JWT objects are thus represented as three Base64url parts and concatenated with ‘.’ (xxxxx.yyyyy.zzzzz)

**HEADER**

The header must be composed of:
- Token type (“typ”: Type)
- Hashing Algorithm (“alg”: Algorithm):

Header example:
{
"alg": "HS256",
"typ": "JWT"
}

Valid algorithm are as follow:

“alg” Algoritmo usado:

```
HS256 HMAC using SHA-256 hash algorithm
HS384 HMAC using SHA-384 hash algorithm
HS512 HMAC using SHA-512 hash algorithm
RS256 RSASSA using SHA-256 hash algorithm
RS384 RSASSA using SHA-384 hash algorithm
RS512 RSASSA using SHA-512 hash algorithm
ES256 ECDSA using P-256 curve and SHA-256 hash algorithm
ES384 ECDSA using P-384 curve and SHA-384 hash algorithm
ES512 ECDSA using P-521 curve and SHA-512 hash algorithm
none No digital signature or MAC value included
```

**PAYLOAD**

The payload content depends on the Alastria Object type: AT, AS and AIC.

**SIGNATURE**

Signature includes header and payload and must use the hashing algorithm specidied in the header

WHen HMAC a secret sharing signature is used:

HMACSHA256(
base64UrlEncode(header) + "." +
base64UrlEncode(payload),
secret)

WHen RSA or ECDSA is used, the signature is performed using the sender Private key so the identity of the sender is proofed.
Ethereum uses SHA3-256 (RSASHA256) algorithm that is the recommended algorithm.

RSASHA256(
base64UrlEncode(header) + "." +
base64UrlEncode(payload),
RSA private key)
 

## 0.1 Alastria Token (AT)

Header and signature parts follow JWT rules as explained in  section [0. Objects Definition](0.-Objects-Definition)

**PAYLOAD**

The following fields are mandatory:
- “iss”: Issuer. Alastria DID of the sender (issuer) of the AT, could be an Issuer or a Service Provider in Alastria ID model terms.
- “gwu”: GatewayURL. Sender's url gateway.
- “cbu”: CallbackURL. Callback URL to wich user answer (including user public key) should be addressed.
- "ani": AlastriaNetworkId. Network Identifier of an Alastria ID compatible network
- “iat”: IssueAt. Issuance date of the AT.
- “exp”: ExpirationTime. The Expiration time of the AT.

Optional fields are as follows:
- “nbf”: NotBefore. Token activation date
- “jti”: JWTID. JWT unique identifier

Alastria Token payload example:
```
{
"jti ": "slfkjs-0923-...",
"iss": ""DID:ala:quor:redT:bc0..."",
"gwu": "http://www.gateway_socio.com",
"cbu": "http://www.backend_service_provider.com/callback",
"ani": "1",
"iat": 14344660338,
"exp": 15346639338,
"nbf": 14344660338
}
```

## 0.2 Alastria Session (AS)

Header and signature parts follow JWT rules as explained in  section [0. Objects Definition](0.-Objects-Definition)

**PAYLOAD**

The following fields are mandatory:
- “iss”: Issuer. Alastria DID of the sender (issuer) of the Alastria Session, usually the User in Alastria ID model.
- "context": The context of the JWT
- "pku": UsersPublicKey. The Hex coded (with initial 0x) Public Key of the user (issuer of the AS)
- "data": VerifiedAT. Coded as a 64BaseURL JWT. An AS is sent by the user to perform authenticaton in response of a given Alastria Token
- "exp" expiration time

Optional fields are as follows:
- “nbf”: NotBefore. Token activation date
- “jti”: JWTID. JWT unique identifier

Alastria Session payload example:
```
{
"jti ": "slfkjs-0923-...",
"context": "https://w3id.org/did/v1"
"iss": "DID:ala:quor:redT:bc0...",
"pku":"bc0...",
"data":"bc0...",
"iat": 14344660338,
"exp": 15346639338,
"nbf": 14344660338,
}
```

## 0.3 Alastria ID Creation (AIC)
Is the JWT object sent by the subject from her wallet to register an Alastria DID, thus completing the creation of an Alastria ID.

**PAYLOAD**

The following fields are mandatory:
"createAlastriaTX":createAlastriaTX. Hex coded (with initial 0x) createAlastriaID Transaction signed by the subject.
"alastriaToken":alastriaToken. Received Alastria Token JWT, the Alastria token is **not signed by the subject**, because it is included in a **subject signed** JWT, the AIC.
"publicKey":publicKey. Hex coded (without initial 0x) Subject's Public Key.

Alastria Identity Creation payload example:
```
{
"createAlastriaTX":"0xf9...",
"alastriaToken":"ey...",
"publicKey":"2e..."
}
```
[TODO cpastor]

# 1. Alastria ID Creation Flows

## US-1.2 Alastria ID Creation

Una vez que el wallet construye ese objeto con ayuda de la librería, el wallet lo firma y se lo envía a la entidad
gracias a que conoce la dirección de callback que se encontraba dentro del Alastria Token.

## US-1.3 Legacy Onboarding with Alastria ID

## US-1.4 Alastria ID & Legacy ID Linking


# 2. Alastria ID Regular Use Flows
## US-2.1 Alastria ID Authentication
### US-2.1.1 Alastria ID Authentication
## US-2-2 Credentials
### US-2.2.1 Credential Issuance
### US-1.2.2 Credential Revocation
### US-1.2.3 Credential Query Status
### US-1.2.4 Expiring Credential
## US-2-2 Presentations
### US-2.2.1 Present Presentation
### US-1.2.2 Withdraw Presentation
### US-1.2.3 Presentation Query Status
### US-1.2.4 Expiring Presentation

# 3. Alastria ID recovery Flows

# 4. Alastria ID end of life Flows
