# Architecture Overview

SecureComm follows a client-centric security architecture.

## Components

- Client Applications  
  Responsible for key generation, encryption, and decryption.

- Relay Server  
  Facilitates message delivery without access to plaintext or cryptographic keys.

## Trust Boundaries

The relay server is treated as an untrusted intermediary.

All cryptographic trust exists exclusively between clients.
