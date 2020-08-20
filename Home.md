This document provides a technical specification about how microkv is designed and implemented.

> Before reading, consider a look at the [Threat Model](https://github.com/ex0dus-0x/microkv/wiki/Threat-Model) document to understand the types of attacks that microkv aim to mitigate against, and the security invariants that are upheld. 

## Technical Description

### What microkv Is

__microkv__ is a minimal security-focused _key-value store_, which enables users and developers to store key-value pairs in a persistent and secured state. __microkv__ is implemented such that key-value pairs can index not only primitive types, but also well-formed, serializable structured types, making them an appealing alternative for database implementations that are strict with how data is persisted (ie with tables).

__microkv__ is comprised of a base library, which enables developers to implement alongside their application. __microkv__ also supports a proof-of-concept CLI application that enables a user to interact with it via their command line.

### What microkv Isn't

microkv is _not_ a replacement for relational databases, or even many of the industry-grade key-value store implementations out there. Relational / SQL-based database implementations often are much more feature-rich, and rely on an [ACID](https://en.wikipedia.org/wiki/ACID)-based transactional model that a key-value store may not adhere to.