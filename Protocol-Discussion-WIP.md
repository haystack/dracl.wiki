DRACL
=====

# Purpose

The purpose of dracl is to provide a distributed access conrol list mechanism.
This protocol allows users to access content without identifying themselves and
without (overly) trusting or relying on third parties.

# Terminology

## Actors

There are four parties in this system:

Authentication Agent
: The agent responsible for managing a producer's "friends list", distributing
  access keys, and distributing access control lists (ACLs).

Producer
: The producer is the user uploading and assigning access to a resource.

Consumer
: The consumer is the user accessing a resource.

Service
: The service is the service using DRACL to control access to its content.

## Other

Additoinally, we define the following terms:

User Agent
: The browser acting on behalf of a user.

User
: The user (the person). Either the producer, consumer, or both.

Group
: A group of consumers that share access to a common group key.

ACL
: An object that can be used to check access to a resource.

Resource
: Content restricted by an ACL.

## Knowledge Constraints

The service may know:
 * A resource's producer.
 * The resource being served (unless encrypted)

The producer may know:
 * The groups it administers and their members.
 * The identities of the members that have retrieved a group key

The consumer may know:
 * The groups it is a part of.
 * If two consumers collude, they may find the intersection of the groups to which they belong.
 * Resources accessible to a group of which the user is a member.
 * A resource's producer

The authentication agent may know:
 * Its producers' groups.
 * The members of its producers' groups.
 * The services used by its producers and the groups used on said services.
 * When a user requests access to a group key.

Explicit Negative Constraints:
 * An authentication agent SHOULD NOT be able to act on behalf of any party
   using it's service. This constraint MAY be relaxed to make account recovery
   possible.
 * A service MUST NOT be able to determine the members of a group.
 * A service MUST NOT be able to access a producer's resources on other
   services.

## Protocols

The following is a broad overview of the protocol assuming a reasonable
authentication method.

### Initialization (both producers and consumers)

On initial signup, user agents generates "user keypairs" (or use existing GPG
keys).

The user agent must also generate a symmetric key (likely derived from a
passphrase). This key is the data key and is used to encrypt any sensitive
information (private keys etc) stored on the authentication agent. This allows
the authentication agent to store private keys on behalf of the user without
allowing it to masquerade as the user.

The intermediate data key is used instead of just turning the password into a
key to allow the user to easily change his or her password.

### Create ACL

At any time, a service may request an ACL from the producer's user agent. When
making this request, the service specifies whether it wants an asymmetric or
symmetric ACL and provides a human readable description of the request. The
producer's user agent may either return a NAK or an ACL of the requested form
(asymmetric or symmetric).

To make the ACL itself, the producer's user agent contacts it's authentication
provider, chooses the members of the ACL, downloads the relevant group keys,
generates the necessary resource keys and then generate the ACL locally (in the
user agent).

#### Protocol

```
Service         Publisher           Authentication Agent
   |-(ACL Request)->|                        |
   |                |<-(Choose ACL Members)->|
   |                |<-(Download Group Keys)-|
   |          <Generate ACL>
   |<-(Upload ACL)--|
```

#### ACL Request

```python
{
  "type": "ACL-Request",
  "subtype": "symmetric",
  "description": "Human readable description..."
}
```

#### ACL

Any ACL can include up to 8 group keys (because I like the number 8). If fewer
than 8 group keys are included, random data should be used to fill the
remaining space. This way, the number of people with access to a resource is
undeterminable.

If more than 8 groups must be included, the authentication agent should create
anonymous groups (litterally just unnamed groups). The composition of these
groups is up to the authentication agent but should probably be based on passed
ACL composition. Unlike in named group creation, the producer's user agent
should not prompt the user while creating anonymous groups. This is not a
security issue because the "name" of the group is simply be a list of members
of the group.

Note: We could just stick with 1 group per ACL however, allowing multiple
groups per ACL could significantly limit the number of groups in the system.

```python
def symmetricACL(producerKey, groupKeys):
  resourceKey = generateSymmetricKey()
  data = makeTickets(groupKey, resourceKey)

  return {
    "type": "ACL",
    "subtype": "symmetric",
    "serviceData": resourceKey,
    "consumerData": {
      "producer": producerID, # This will probably be something of the form producer@domain
      "data": data,
      "signature": Sign(producerKey.private, data)
    }
  }

def asymmetricACL(producerKey, groupKeys):
  # Note, it might be possible to optimize this by using an intermediate
  # symmetric key. (tickets(inter_key), encrypt(inter_key, big_public_key))
  resourceKey = generateAsymmetricKey()
  data = makeTickets(groupKey, resourceKey.private)

  return {
    "type": "ACL",
    "subtype": "asymmetric",
    "serviceData": resourceKey.public,
    "consumerData": {
      "producer": producerID,
      "data": data,
      "signature": Sign(producerKey.private, data)
  }


def makeTickets(groupKeys, resourceKey):
  ticketSet = [AnonEncrypt(groupKey, resourceKey) for k in groupKeys)]

  tag = SHA256(ticketSet)
  tagSet = [AnonEncryptDet(groupKey, tag) for groupKey in groupKeys]

  # Padding is added to ensure that the number of included group keys cannot be
  # guessed. Basically, add fake "tags" and "tickets" filled with random data.
  # May not really be necessary.
  return {
    "tags": tagSet + padding,
    "tickets": ticketSet + padding
  }
```

### Create Group

To create a group, the producer's user agent generates a group key (asymmetric
or symmetric) and uploads it to the authentication agent.

#### Named Group

Named groups should be of the (very rough) form:

```python
{
  "group": {
    "name": "Group Name",
    "publicKey": publicKey, # if asymmetric
    "id": some_unique_id
  },
  "private": Encrypt(dataKey, {
    "hash": SHA256(group), # Used to verify integrity of the group name.
    "privateKey": privateKey
  })
}
```

If the group key is symmetric, the publicKey field must obviously be absent.

#### Unique Group

Every "contact" is a member of a unique group. A unique group is simply a named
group that contains a single member.

#### Anonymous Group

Unlike named groups, anonymous groups contain a list of members instead of a name.

```python
{
  "group": {
    "members": [ group_1_id, group_2_id ],
    "publicKey": publicKey, # if asymmetric
    "id": some_unique_id
  },
  "private": Encrypt(dataKey, {
    "hash": SHA256(group), # Used to verify integrity of the group name.
    "privateKey": privateKey
  })
}
```

### Add To Group

To add a consumer to a group, the producer encrypts the group's secret (or
symmetric) key with the consumer's public key and uploads this encrypted key to
the authentication agent.

### Remove From Group

To remove a consumer from a group, the group must be recreated without the
member to be removed. While this simply means using the new group key for newly
uploaded resources, access to old resources must somehow be revoked (not all
resources are static, for example, a set of photos).

#### Membership Revocation Ideal

Ideally, we would be able to transition group keys anonymously as follows:

    Given:
        Group Key A (Pa, Sa), Group Key B (Pb, Sb)
        Resource Secret Ra, Resource Secret Rb
    
    The producer must be able to compute `cert = mkcert(Pa, Sa, Pb, Sb)` such
    that cert reveals neither Sa nor Sb.

    The authentication agent must be able to compute `proof = mkproof(cert, Pa,
    Pb, E(Pa, Ra), E(Pb, Rb))` such that proof reviels neither Pa, Pb, Sa, nor
    Sb.

    The service must be able to compute `verify(proof, E(Pa, Ra), E(Pb, Rb))`
    such that verify returns TRUE iff the cert input to proof was `mkcert(Pa,
    Sa, Pb, Sb)`.

We would also need blind asymmetric encryption to compute `E(Pb, Rb)` without
revealing `Rb` to the authentication agent (this should be possible).

#### Membership Revocation Realistic

A more secure but unfortunately inefficient solution is to use two group keys,
one controlled by the authentication agent and the other controlled by the
producer. On creation, the ACL would only contain the 

