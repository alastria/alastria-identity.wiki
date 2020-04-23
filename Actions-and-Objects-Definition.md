On this page you can find all the technicals details of the [Alastria ID Workflows](https://github.com/alastria/alastria-identity/wiki/Alastria-ID-Workflows), including some technical sequence diagrams and the definition of some Alastria objects like Alastria Token(AT) and Alastria Identity Creation (AIC). 

Still work in progress.
# 0. Objects Definition
## 0.1 Alastria Token (AT)

El Alastria Token deber seguir la estructura:
- Cabecera
- Contenido (Payload)
- Firma

El token es representado por una secuencia de las tres partes (cabecera, contenido y firma) codificadas en Base64url y separadas por ‘.’ (xxxxx.yyyyy.zzzzz)

CABECERA

Debe incluir:
- Tipo de token (“typ”: Type)
- Algoritmo de hashing (“alg”: Algorithm):

Ejemplo de cabecera:
{
"alg": "HS256",
"typ": "JWT"
}

La siguiente tabla muestra los diferentes algoritmos de hashing:

“alg” Algoritmo usado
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

CONTENIDO

El contenido debe incluir:
- Alastria ID del proveedor que envía el token (“iss”: Issuer).
- URL del gateway del proveedor (“gwu”: Gateway url).
- URL del callback a la que se debe responder con la dirección pública del usuario (“cbu”: Callback url).
- Identificador de la red Alastria ("ani": Alastria network id)
- Fecha de emisión (“iat”: Issue at).
- Fecha de caducidad (“exp”: Expiration time).

Opcionalmente se puede incluir:
- Fecha de activación del token (“nbf”: Not before)
- Identificador único de token (“jti”: JWT ID)

Ejemplo de contenido:
{
"jti ": "slfkjs-0923-...",
"iss": "0x...",
"gwu": "http://www.gateway_socio.com",
"cbu": "http://www.backend_service_provider.com/callback",
"ani": "1",
"iat": 14344660338,
"exp": 1434663938,
"nbf": 14344660338,
}

FIRMA
La firma debe generarse a partir de la cabecera y contenido, y usando el algoritmo especificado en la cabecera.

En el caso de algoritmo HMAC la firma se haría con un secreto compartido:

HMACSHA256(
base64UrlEncode(header) + "." +
base64UrlEncode(payload),
secret)

Y en el caso de RSA or ECDSA se firmaría con la clave privada del proveedor. Al firmar con la clave privada se puede comprobar que el proveedor que emite el token es quien dice ser. Ethereum usa el algoritmo SHA3-256 (RSASHA256) y es el algoritmo recomendado.

RSASHA256(
base64UrlEncode(header) + "." +
base64UrlEncode(payload),
RSA private key)

## 0.2 Alastria Session (AS)

## 0.3 Alastria ID Creation (AIC)

# 1. Alastria ID Creation
## US-1.2 Alastria ID Creation (AIC)
Se trata de un objeto que construye el wallet cuando un subject quiere crearse un Alastria ID. 
Contiene la siguiente información:
- Transacción del create Alastria ID firmada por el sujeto
- Alastria Token **sin firmar**
- clave pública del sujeto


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
