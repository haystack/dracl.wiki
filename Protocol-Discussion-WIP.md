# DRACL

## Terms

Authentication Agent
: The agent responsible for managing a producer's "friends list", distributing
  access keys, and distributing access control lists (ACLs).

User
: An end user.

Producer
: The producer is the user uploading and assigning access to a resource.

Consumer
: The consumer is the user accessing a resource.

User Agent
: The browser acting on behalf of a user.

Group
: A group of users to which access can be assigned. Groups have group keys.

Service
: The service is the service using DRACL to control access to its content.

## Knowledge Constraints

The service may know:
 * A resource's producer.
 * The resource being served (optional)

The producer may know:
 * Users who have requested access to its group keys.
 * The groups it administers and their members.

The consumer may know:
 * The groups it is a part of.
 * If two consumers collude, they may find the intersection of the groups they
   are members of.
 * Resources accessible to a group of which the user is a member.
 * A resources producer

The authentication agent may know:
 * Its producers' groups.
 * The members of its producers' groups.
 * The services used by its producers and the groups used on said services.
 * When a user requests access to a group key.

## Protocols

The following is a broad overview of the protocol assuming a reasonable
authentication method.

### Initialization (both producers and consumers)

On initial signup, users will generate personal public keypairs (or use existing
GPG keys). This keypair is the "user key" and is used to uniquely identify each
user.

The user must also generate a symmetric key encrypted with a user chosen
passphrase. This key is the data key and is used to encrypt any sensitive
information (private keys etc) stored on the authentication agent. This allows
the authentication agent to store private keys on behalf of the user without
allowing it to masquerade as the user.

The intermediate data key is used instead of just turning the password into a
key to allow the user to easily change his or her password.

### Create Group

To create a group, the producer's user agent must generate an asymmetric group
keypair and upload the public key to the authentication agent. The secret key
should also be uploaded to the authentication agent encrypted with the user's
data key (for safe keeping).

Variant: Symmetric group keys can be used but may cause problems with access
revocation and/or give the authentication agent access to the producer's
resources (see Remove From Group).

### Add To Group

To add a consumer to a group, the producer encrypts the group's secret (or
symmetric) key with the consumer's public key and uploads this encrypted key to
the authentication agent.

### Remove From Group

To remove a consumer from a group, the group must be recreated without the
member to be removed. While this simply means using the new group key for newly
uploaded resources, access to old resources must somehow be revoked (not all
resources are static, for example, a set of photos).

#### Membership Revocation A

The naive solution is to record all resources published to a group and push new
ACLs to all services serving these resources. However, this incurs a massive
up-front penalty and is brittle (services may change/move).

#### Membership Revocation B

A less costly solution is to, again, keep a record of published resources and
create new ACLs up-front but then have the Authentication Agent store them to be
fetched by services as needed. Unfortunately, this still requires quite a bit of
record keeping.

#### Membership Revocation C

Another solution is to tell the Authentication Agent that the group has been
superseded and let the Authentication Agent re-create the ACLs on demand.
Unfortunately, this would give the Authentication Agent access to the content
(the ability to give itself access).

#### Membership Revocation D

In order to extend the above solution such that the authentication agent can't
give itself access to its producer's resources, we would need the following:

    Given:
        Group Key A (Pa, Sa), Group Key B (Pb, Sb)
        Resource Secret Ra, Resource Secret Rb
    
    The publisher must be able to compute `cert = mkcert(Pa, Sa, Pb, Sb)` such
    that cert reveals neither Sa nor Sb.

    The authentication agent must be able to compute `proof = mkproof(cert, Pa,
    Pb, E(Pa, Ra), E(Pb, Rb))` such that proof reviels neither Pa, Pb, Sa, nor
    Sb.

    The service must be able to compute `verify(proof, E(Pa, Ra), E(Pb, Rb))`
    such that verify returns TRUE iff the cert input to proof was `mkcert(Pa,
    Sa, Pb, Sb)`.

We would also need blind asymmetric encryption to compute `E(Pb, Rb)` without
revealing `Rb` to the authentication agent (this should be possible).

#### Membership Revocation E

A more secure solution is to use two keys, one controlled by the user, the other
by the authentication agent.

When updating an ACL, the authentication agent would wrap encrypt the old ACL
with the new key. This way the authentication agent would be able to revoke
access but not grant access.
