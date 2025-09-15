# ID-Nexus

**ID-Nexus** is a decentralized identity verification smart contract built to securely register, verify, and manage digital identities on the blockchain. It ensures users can create identities while giving the contract owner the exclusive right to verify them.

## Features

### 1. Identity Registration

* Users can register their identity by providing:

  * **Name**
  * **Email**
* Each registered identity is stored with a **verified status** (default `false`).
* Prevents duplicate registrations per user.

### 2. Identity Verification

* Only the **contract owner** can verify a user’s identity.
* Once verified, the `verified` field is updated to `true`.
* Verification ensures a trusted identity ecosystem.

### 3. Identity Retrieval

* Anyone can retrieve identity details of a given user.
* Returns:

  * Name
  * Email
  * Verification status

### 4. Identity Deletion

* Users can delete their own identity at any time.
* This permanently removes their record from the system.

## Key Functions

* **register-identity (name, email)**
  Registers a new identity for the caller.

* **verify-identity (user)**
  Allows the contract owner to mark a user’s identity as verified.

* **get-identity (user)**
  Returns identity details of the given user.

* **delete-identity**
  Lets a user remove their own identity.

## Error Handling

* **ERR\_UNAUTHORIZED** – Caller is not the contract owner.
* **ERR\_ALREADY\_REGISTERED** – User already has an identity registered.
* **ERR\_NOT\_FOUND** – Identity not found for the requested user.

## Use Case

ID-Nexus provides a **trust layer for decentralized applications** by ensuring:

* Users can **prove their identity** securely.
* Admins/owners can **verify trusted identities** for KYC, DAO voting, or service access.
* Privacy is maintained since only minimal details (name and email) are stored on-chain.

This makes ID-Nexus suitable for **dApps requiring identity assurance**, such as financial platforms, membership systems, and governance protocols.
