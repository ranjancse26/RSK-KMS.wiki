## Introduction

A secure multi-tenant RSK KMS is a key management service built with the RSK Blockchain and Smart Contracts. The contract is designed to securely manage the sensitive keys which the application or products can make use of. Security and Privacy are two things that are primarily focused on and taken care of as part of the smart contract development.

The Application is responsible for encrypting and decrypting the key values with the help of the "RSA" certificate, whereas the RSK smart contract is for managing the sensitive key info on the RSK blockchain. 

## How it's built?

The RSK KMS is built with smart contracts. There are two aspects to it. The Smart Contract was coded using the Solidity programming language. Whereas the consumer of the contract was built in C# with the help of the popular open-source C# library - NEthereum 

 
## RSK KMS - Source code

<img src="https://github.com/ranjancse26/RSK-KMS/blob/main/images/RSK-KMS-SourceCode.PNG" 
data-canonical-src="https://github.com/ranjancse26/RSK-KMS/blob/main/images/RSK-KMS-SourceCode.PNG" width="210" height="380" />

The RSKKMSFactory follows the factory pattern for creating the Key Management Services by the specified Tenant. A Tenant based key management isolates the sensitive keys by "Tenant".

 
The RSK Simple Key Management Smart Contract Service Deals with the persistence and management of sensitive keys.

 *** The simplest version of the RSK Key Management ***

Inspired by the KMS - The Key management Service provided by Azure, AWS, and other big vendors. Uses the IterableMapping for the key/value pair management. Reused and Enhanced Code - Iterable Mapping  https://solidity-by-example.org/0.6/app/iterable-mapping/


The RSK WhiteLabeled Key Management Smart Contract Service Deals with the persistence and management of sensitive keys
*** The white-labeled version of the RSK Key Management ***
Inspired by the KMS - The Key management Service provided by Azure, AWS, and other big vendors.

 
## RSK KMS Console App

<img src="https://github.com/ranjancse26/RSK-KMS/blob/main/images/RSK-KMS-Console.PNG" 
data-canonical-src="https://github.com/ranjancse26/RSK-KMS/blob/main/images/RSK-KMS-Console.PNG" width="650" height="230" />

## RSK KMS Desktop App

<img src="https://github.com/ranjancse26/RSK-KMS/blob/main/images/RSK-KMS-DesktopApp.PNG" 
data-canonical-src="https://github.com/ranjancse26/RSK-KMS/blob/main/images/RSK-KMS-DesktopApp.PNG" width="600" height="500" />

### Future

•	The next big thing for RSK KMS is to implement the role and permission-based checks or implementing a true authorization using claims or other standard ways.

•	Build a secure system like LastPass.
