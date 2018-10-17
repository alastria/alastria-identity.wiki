# Alastria Identity Contracts

## AlastriaIdentityManager
This is the Alastria Identity Manager contract, allows mapping public keys with the Alastria ID (Proxy contract). Keeps a list of AlastriaId contracts created by the AlastriaIdentityManager. There is a single instance.

Link: https://github.com/alastria/alastria-identity/blob/feature/newIdentityManager/contracts/AlastriaIdentityManager.sol

## Proxy
Each Proxy Contract acts on behalf of the corresponding user, Proxy Contract address is the AlastriaId identifier.  There is an instance per AlastriaId created.

Link: https://github.com/alastria/alastria-identity/blob/feature/newIdentityManager/contracts/proxy.sol

## AlastriaAtesttationRegistry
Holds Attestation State for all the users.  There is a single instance.

Link: https://github.com/alastria/alastria-identity/blob/feature/Registry/contracts/AlastriaAttestationRegistry.sol

Test: https://github.com/alastria/alastria-identity/blob/feature/Registry/test/AlastriaAttestationRegistry.js

## AlastriaPublicKeyRegistry
Holds PublicKey value & state for all the users. There is a single instance.

Link: https://github.com/alastria/alastria-identity/blob/feature/Registry/contracts/AlastriaPublicKeyRegistry.sol

Test: https://github.com/alastria/alastria-identity/blob/feature/Registry/test/AlastriaPublicKeyRegistry.js

## AlastriaClaimRegistry (WIP)
Holds Claim State for every user. There is a single instance.

Link: https://github.com/alastria/alastria-identity/blob/feature/Registry/contracts/AlastriaClaimRegistry.sol

Test: https://github.com/alastria/alastria-identity/blob/feature/Registry/test/AlastriaClaimRegistry.js
