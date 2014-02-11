DRACL
=====

# Purpose

The purpose of dracl is to provide a distributed access control list mechanism.
This protocol allows users to access content without identifying themselves and
without (overly) trusting or relying on third parties.

# Terminology

## Actors

There are five parties in this system:

Authentication Agent
: The agent responsible for managing a producer's "friends list" and revoking access.

Distribution System
: The subsystem responsible for distributing keys/other encrypted resources.
  This might be the same service as the authentication agent.

Producer
: The producer is the user uploading and assigning access to a resource.

Consumer
: The consumer is the user accessing a resource.

Service
: The service is the service using DRACL to control access to its content.

## Other

Additionally, we define the following terms:

User Agent
: The browser acting on behalf of a user.

User
: The user (the person). Either the producer, consumer, or both.

Named Group
: A (named) group of groups that share access to a common group key.

Anonymous Group
: A (unnamed) group of groups that share access to a common group key.

User Group
: A "group" containing exactly one consumer.

ACL
: An object that can be used to check access to a resource.

Resource
: Content restricted by an ACL.

# Knowledge Constraints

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

# Conventions

In code blocks:

 1. `Encrypt(a, b)` encrypts `b` with key `a`.
 2. `Signed(a, b)` returns a `b` signed with `a`.
 3. `Decrypt(a, b)` decrypts `b` with key `a`.
 4. `AnonEncrypt(a, b)` is the same as `Encrypt(a, b)` but the result is
    anonymous.
 5. `AnonDecrypt(a, b)` is the same as `Decrypt(a, b)` but it reverses
    `AnonEncrypt(a, b)`

Additionally, all encryption is assumed to be randomized and authenticated.

# Protocol

## Initialization (both producers and consumers)

On initial signup, user agents generate "user keypairs" (or use existing GPG
keys). When this document refers to `consumerKey` or `producerKey`, it is
refering to a "user keypair".

The user agent must also generate a symmetric `dataKey`. This key is is used to
encrypt any sensitive information (private keys etc) stored on the
authentication agent. This allows the authentication agent to store private
keys on behalf of the user without allowing it to masquerade as the user. This
dataKey should, in turn, be encrypted with a password chosen by the user and
uploaded to the authentication agent for safe keeping. The intermediate data
key is used instead of just turning the password into a key to allow the user
to easily change his or her password.


## Signup

When signing up with an authentication agent, the user should generate a new
asymmetric keypair called the sharedKeypair and share it with the
authentication agent. This keypair will be used in cases where the
authentication agent needs to act on behalf of the user.

## Create ACL

At any time, a service may request an ACL from the producer's user agent. When
making this request, the service specifies whether it wants an asymmetric or
symmetric ACL and provides a human readable description of the request. The
producer's user agent may either return a NAK or an ACL of the requested form
(asymmetric or symmetric).

To make the ACL itself, the producer's user agent contacts it's authentication
provider, chooses the members of the ACL, downloads the relevant group keys,
generates the necessary resource keys and then generate the ACL locally (in the
user agent).

```
Service         Publisher           Authentication Agent
   |-(ACL Request)->|                        |
   |                |<-(Choose ACL Members)->|
   |                |<-(Download Group Keys)-|
   |          <Generate ACL>
   |<-(Upload ACL)--|
```

### ACL Request

```python
def createACLRequest(description, revocable=False, symmetric=True):
  return {
    "type": "ACL-Request",
    "subtype": "symmetric" if symmetric else "asymmetric",
    "description": description, # Human readable
    # Request that the ACL be revocable. Useful for mutable resources. This is
    # a (polite) request and may be ignored by the user.
    "revocable": revocable
  }
```

### ACL

Any ACL can include up to 8 groups (because I like the number 8). If fewer
than 8 group are included, fake/random data should be used to fill the
remaining space. This way, the number of people/groups with access to a
resource is indeterminable.

If more than 8 groups must be included, the authentication agent should ask the
user agent to should create anonymous groups (literally just unnamed groups).
The composition of these groups is up to the authentication agent but should
probably be based on previous ACL composition (make anonymous groups from
common pairs).

Note: We could just stick with 1 group per ACL however, allowing multiple
groups per ACL could significantly limit the number of groups in the system.

```python
def symmetricACL(producerKey, group_ids):
  resourceKey = generateSymmetricKey()

  return {
    "type": "ACL",
    "subtype": "symmetric",
    "serviceData": resourceKey,
    # This is an optional field that specifies what key (asymmetric),
    # revoke a group's access to this resource. See Revocation.
    "revocationKey": ID(sharedKeypair),
    # Note: We could theoretically just use a symmetric key here:
    "members": Encrypt(sharedKeypair.public, group_ids),
    "consumerData": Signed(producerKey.private, {
      "type": "ACL Challenge",
      "subtype": "symmetric",
      "revocationKey": ID(sharedKeypair),
      "producer": producerID, # This will probably be something of the form producer@domain
      "data": makeTickets([lookupGroupKey(group_id) for group_id in group_ids], resourceKey),
    })
  }


def asymmetricACL(producerKey, group_ids):
  # Note, it might be possible to optimize this by using an intermediate
  # symmetric key. (tickets(inter_key), encrypt(inter_key, big_public_key))
  resourceKey = generateAsymmetricKey()

  return {
    "type": "ACL",
    "subtype": "asymmetric",
    "revocationKey": ID(sharedKeypair),
    "members": Encrypt(sharedKeypair.public, group_ids),
    "serviceData": resourceKey.public,
    "consumerData": Signed(producerKey.private, {
      "type": "ACL Challenge",
      "subtype": "asymmetric",
      "revocationKey": ID(sharedKeypair),
      "producer": producerID,
      "data": makeTickets([lookupGroupKey(group_id) for group_id in group_ids], resourceKey.private),
    })
  }


def getGroupSecret(key):
  # Returns some shared secret for the group. Here, I just return SHA256(privateKey)
  return SHA256(key.private)

def makeTickets(groupKeys, resourceKey):
  ticketSet = [AnonEncrypt(groupKey, resourceKey) for k in groupKeys)]


  # The tags are an optimization. As the tickets will be encrypted
  # anonymously, finding the right ticket would usually take up to 8*g
  # (potentially asymmetric) decryption operations where g is the number of the
  # number of groups assigned by this producer to the consumer (try each
  # ticket with each group key). The tags, however, allow the consumer to
  # perform g+2 sha256 sums calculations to find the right ticket and 1
  # decryption to decrypt it.

  tag = SHA256(ticketSet)
  tagSet = [SHA256(getGroupSecret(groupKey), tag) for groupKey in groupKeys]

  # Padding is added to ensure that the number of included group keys cannot be
  # guessed. Basically, add fake "tags" and "tickets" filled with random data.
  # May not really be necessary.
  return {
    "tags": tagSet + padding,
    "tickets": ticketSet + padding
  }
```

## Encrypted Resource

In addition to ACL's for protecting resources, resources can be directly
encrypted with group keys. Encrypted Resources are basically symmetricACL's
except that the resourceKey is used to encrypt the actual resource and is not
given to the service.

```python
def encryptedResource(producerKey, groupKeys, resource):
  resourceKey = generateSymmetricKey()
  return Signed(producerKey.private, {
    "type": "Resource",
    "producer": producerID, # This will probably be something of the form producer@domain
    "tickets": makeTickets(groupKey, resourceKey),
    "resource": Encrypt(resourceKey, resource)
  })
```

## Friend

When a producer adds a consumer to his or her "friend list", the producer's
user agent creates a new "user" group (with a symmetric key) containing only
the specified user. The user group key will probably be encrypted with the
consumer's public key and transfered to the consumer either via the
distribution system (described later) or sent directly via a side channel
(email etc.).

Assigning each user a user group key (1) reduces this system's dependency on
asymmetric encryption (making it easier to fix if quantum computing ever
becomes a reality) and (2) makes access control and group assignments easier
(keep reading).

For further details, see the User Group section.

## Groups

Groups are the basic unit of access control.

To create a group, the producer's user agent generates a group and uploads it
to the authentication agent. More specifically, the authentication agent asks
the user agent to make a group, the user agent generates the group key and
relevant data structures, and then returns the group to the authentication
agent.

```
Producer     Authentication Agent
   |<--(Request Group)-|
   |--(Group or NAK)-->|
```

There are three types of groups: named, anonymous, and user.

### Named Group

Named groups are analogous to Google Plus circles. They can contain other
groups (including user and anonymous groups). Additionally, they are mutable.


#### Create

When creating a named group, the user agent MUST ask the user for confirmation.

This is a very quick and dirty sketch of a named group creation function.

```python
# Authentication Agent
def createNamedGroupRequest(group_name, members=[]):
  return {
    "type": "Group Create",
    "subtype": "named",
    "name": group_name,
    "members": members
  }

# User Agent
def createNamedGroup(producerKey, group_name, members=[], supersedes=None):
  secretKey = generateSymmetricKey()
  group_def = {
    "type": "named",
      "name": group_name,
      "id": generateGroupId(),
      "members": [],
      "supersedes": supersedes
  }

  group = {
    "type": "Group",
    "group": group_def,
    "private": Encrypt(dataKey, {
      "hash": SHA256(group_def), # Used to verify integrity of the group name.
      "secretKey": secretKey
    })
  }

  # Give access to superseded group
  if supersedes:
    distributeResource(encryptedResource(producerKey, [lookupGroupKey(supersedes)], secretKey))

  # Initial Members
  if members:
    addMembersToGroup(producerKey, group, members)

```

#### Add Member

To add a member (either a named group or user group), to a named group, the
authentication agent passes an "Add To Group" request to the producer's user
agent. If the producer chooses to add the members to the group, the user agent
will decrypt the group's secretKey and wrap it in an encrypted resource
decryptable by the new members. It will then distribute this encrypted group
key using the distribution system.

```
Producer     Authentication Agent    Distribution System
   |<------(Add Member)-|                   |
   |--(Updated Group)-->|                   |
   |                                        |
   |---(Encrypted Group Keys)-------------->|
```

```python
# Authentication Agent
def createAddMembersToGroupRequest(group_id, member_ids):
  return {
    "type": "Group Add",
    "group_id": group_id,
    "members": member_ids,
  }

# User Agent
def addMembersToGroup(producerKey, group, members):

  # skipped: ... Add Members to group structure, regenerate the hash, and re-encrypt ...

  group_key = getGroupKey(group)
  member_keys = [getGroupKey(member) for member in members] # Remember, group members are always groups.

  while member_keys:
    distributeResource(encryptedResource(producerKey, member_keys[:8], group_key))
    member_keys = member_keys[8:]

  return group

```

#### Remove Member

To remove a consumer from a group, the group must be recreated without the
member to be removed. While this will prevent the consumer from accessing newly
created resources, he or she will, by default, retain access to past resources.
To remove access, the user's access to a resource must be revoked on a resource
by resource basis.


```
Producer  Authentication Agent    Distribution System
   |<-(Remove Member)-|                   |
   |---(New Groups)-->|                   |
   |                                      |
   |---(Encrypted Group Keys)------------>|
```

```python

def removeMembersFromGroup(producerKey, group, members):
  new_group = createNamedGroup(group["group"]["name"], members=list(set(group["group"]["members"]) - set(member_ids)), supersedes=group_id)
  containing_groups = findGroupsWithMember(group)
  # ... Recreate `containing_groups` recursively. (TODO)

```

### Anonymous Group

Unlike named groups, anonymous groups contain a list of members instead of a
name. Additionally, anonymous groups are immutable. Basically, they are a way
of transparently grouping named/user groups together if more than 8 groups are
given access to a resource.

#### Create

To create an anonymous group, the authentication agent asks the producer's user
agent to create an anonymous group from a list of members. The user should not
be prompted by the user agent on anonymous group creation (they can't be used
to trick the user).

```python
# Authentication Agent
def createAnonymousGroupRequest(group_ids):
  return {
    "type": "Group Create",
    "subtype": "anonymous",
    "members": group_ids
  }


# User Agent
def createAnonymousGroup(producerKey, members):
  group_id = generateGroupId()
  secretKey = generateSymmetricKey()
  group = {
    "type": "Group",
    "group": {
      "type": "anonymous",
      "members": member_ids,
      "id": group_id
    },
    "private": Encrypt(dataKey, {
      "hash": SHA256(group), # Used to verify integrity of the group name.
      "secretKey": secretKey
    })
  }

  addMembersToGroup(producerKey, group, members)
  return group
```


### User Group

Every friend is a member of a unique group. A user group is simply an immutable
named group that contains a single member. However, the single member is NOT
another group (like anonymous/named groups).

#### Create

```
Producer      Authentication Agent    Distribution System
   |<-(Create User Group)-|               |
   |---(User Group)------>|               |
   |                                      |
   |---(Encrypted User Group)------------>|
```

```python
def createUserGroup(name, consumerKey, consumerId):
  secretKey = generateSymmetricKey()
  user_group = {
    "type": "Group",
    "group": {
      "type": "user",
      "name": name,
      "id": consumerId
    },
    "private": Encrypt(dataKey, {
      "hash": SHA256(group), # Used to verify integrity of the group name.
      "secretKey": secretKey
    })
  }
  distributeResource(Encrypt(consumerKey.public, secretKey))
```

## Authentication

Quick overview:

 1. The authentication agent generates a challenge and encrypts it with the
    resourceKey.
 2. The authentication agent sends the challenge and the ACL's consumerData
    block to the consumer.
 3. The consumer checks the signature on the consumerData block. Otherwise, fail.
 4. The consumer tries to decrypt the attached tickets to retrieve the
    resourceKey. If that fails, the consumer updates his or her group keys and
    tries again. If it still fails, the consumer fails.
 5. The consumer decrypts the challenge.
 6. The consumer checks the challenge condition expression. If it fails, the consumer should fail.
 7. The consumer returns the contained secret token to the service.

Note: All failures must be identical. The service (or someone impersinating the
service) should never know why a consumer failed.


```
Service               Producer      Authentication Agent    Distribution System
   |<-(Request Resource)-|                     |                    |
   |---(Challenge)------>|                     |                    |
   |           <Try with cached keys>          |                    |
   |                     |-(Request New Keys)->|                    |
   |                     |<-(New Keys)---------|                    |
   |           <Try with new keys>             |                    |
   |                     |--------(Request New Keys)--------------->|
   |                     |<----------(New Keys)---------------------|
   |                     |--(Cache Keys)------>|                    |
   |           <Try with new keys>             |                    |
   |           <Check conditions>              |                    |
   |<--(Ticket)----------|                     |                    |
   |---(Resource)------->|                     |                    |
```

### Challenge

A challenge must consist of both a secret token and a condition:

```python
{
  "token": mySecret,
  "condition": (...)
}
```

The token can be any secret defined by the service.

The condition expression is used to prevent man in the middle attacks. It is a
boolean expression that can contain arbitrary assertions. If an assertion is
not understood by the consumer, it is treated as false.

For example, a condition might be:
```
  (expires "some-datetime") && (domain "my-service.com") && (ssl "true")
```

### Decrypting Tickets

Recall, the tickets are in the form:

```python
{
  "tags": [tagA, tagB, ...]
  "tickets": [encryptedTicketA, encryptedTicketB, ...]
}
```

To decrypt the attacked tickets, the consumer iterates through his or her group
keys for a specific consumer and attempts to match them against each tickets
"tag":

```python
def decryptTickets(producerId, ticketData):
  tags = ticketData["tags"]
  tickets = ticketData["tickets"]
  baseTag = SHA256(tickets)
  tagMap = { tag: ticket for tag, ticket in zip(tags, tickets) }

  for groupKey in groupKeysForProducer(producerId):
    tag = SHA256(baseTag, getGroupSecret(groupKey))
    if tag in tagMap:
      return AnonDecrypt(groupKey, tagMap[tag])
```


## Revocation

For a consumer's access to a resource to be revoked, the following conditions must be met:

  1. The resource must be revocable.
  2. The service must ask the authentication agent for an updated ACL.
  3. A member must have been removed from one of the groups.

If these conditions are met, the authentication agent will issue a revocation
ACL that includes the updated groups. This ACL is created by the authentication
agent itself (without producer intervention) and must be signed with the ACL's
`revocationKey`.

```python
def createRevocationACL(acl):
  assert acl["revocationKey"] == ID(sharedKeypair)

  if acl["subtype"] == "symmetric":
    return symmetricACL(sharedKeypair, Decrypt(sharedKeypair.private, acl["members"]))
  else:
    return asymmetricACL(sharedKeypair, Decrypt(sharedKeypair.private, acl["members"]))

```

When a consumer then requests a resource protected by both a normal ACL and a
revocation ACL, the consumer MUST authenticate against the revocation ACL
*first* and the normal ACL *second* (so that a consumer with no prior knowledge
cannot tell if he or she has been revoked). This way, a misbehaving
authentication may only (a) deny service or (b) fail to revoke access but (c)
may not gain access to the resource.

# Distribution

There are a couple of options for distributing encrypted resource (including
keys). The simplest is a basic JSON API.

We could also use something like bittorrent however, this could have some
privacy implications (reveal information about who knows who) and could also
add quite a bit of overhead downloading/storage. On the otherhand, this could
pretty much take the authentication agent out of the picture (if the producer
doesn't care about revocation).

# Browser Integration

See [[JavaScript API]] (out of date).

# User Interface

Currently, only: [[Mockups: Create ACL]]

