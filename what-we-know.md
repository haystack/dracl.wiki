WIP. Sorry about any grammar mistakes.

# What we want

We want the following magic box:

     Consumer                             Host
     --------                             ----
                        +---------+
    {Consumer State} -> |         | <- {Content Resource State (for a resource)}
                        | *MAGIC* | <- {time()}
                        |         | -> access?
                        +---------+

## Efficiency

* The consumer should only have refresh its state (over the network) once per
  day or *maybe* once per hour.
* The content host should not initiate *any* network connections.

## Simplicity

We would like to avoid having content hosts run special DRACL servers. Instead,
we would like to have provide two functions: `make_challenge(acl)` and
`verify_response(acl, challenge, response)`. Therefore, we establish the
following rules:

* The content host should be stateless with respect to authentication. The
  consumer should be responsible for storing any intermediate state.
* Authentication should complete in one round trips (challenge, response). That
  is, two steps and two function calls.

## Privacy/Security

* This protocol should return false if any party inputs partial state.
* A read-only compromise of the content host should not allow an attacker to
  authenticate as a consumer for any resource.
* Preferably, the authentication provider would store no (or little) secret
  state on internet facing servers.

# Pitfalls

## Authenticating with partial state reveals groups (over time)

If a consumer can authenticate with part of its state, it can categorize
resources by which pieces of its state can be used to access each resource and
which pieces of state can't. If it knows anything about which other users can
access each resource (for example, messages often address the readers by name),
it can categorize users by the resources they can access. By transitivity, it
can categorize users by the state it needed to authenticate.

## Content hosts should not store secret state

If a content host stores secret state, this state will have to be replaced on
break in. Furthermore, if this state can be used to authenticate and access
resources, an information disclosure exploit becomes a read-write exploit.

In practice, this means that all authentication should use asymmetric crypto.

## Cached Credentials and Privacy

As a general rule, caching/reusing state tends to leak information. However, I
can't quite formalize this observation.

# Been There, Done That

## Stupid Always Online Scheme

This is a very simple authentication scheme that gives us *everything* we want
in terms of privacy/security and simplicity but is terribly inefficient in terms
of network communication.

### Protocol

To create an ACL, a publisher creates a list of uids/gids that can access the
content and encrypts it with a symmetric secret key.

To access a resource:

1. The content host sends the ACL to the consumer.
2. The consumer authenticates with the publisher's authentication provider and
   uploads the ACL.
3. The authentication provider decrypts the ACL, verifies that the consumer
   should be able to access the content, then signs the ACL certifying that this
   user should be able to access the content.
4. The consumer gives this certificate to the content host.

### Why not?

1. The content host needs to be in the loop (hot path) for *every* transaction.
2. A break-in at the authentication provider's server compromises the entire
   system.
3. The authentication provider learns when any user tries to access any content.

## Stupid Precompute Scheme

Basically, take the always online scheme and precompute the signatures. That is,
every client gets a certificate/token for every resource it can access.

### Why not?

1. If we use certificates, tons of up-front computation. If we use tokens, we
   have to modify ACLs to revoke access.
2. Publishers need to remember every piece of content they have ever published
   and who has access to it.
3. Consumers need to remember every piece of content they have access to.

## Group Secret Keys

Every group is identified by a unique secret key.

### Protocol

To create an ACL, generate a resource specific asymmetric keypair, encrypt the
secret key with every group key for every group that should be able to access
the resource, and sign this encrypted set. The ACL is the public key + the
signed encrypted set.

To authenticate, a consumer downloads the encrypted set, checks the signature, and tries
decrypting each entry. If the consumer succeeds in decrypting an entry, it
proves it knows the asymmetric secret key (by, e.g., signing some document).

### Why not?

1. Producers can't "take back" group keys so, to remove a consumer from a group,
   the producer must re-create that group with a new key. This means that, if
   the producer wants the removed user to loose access to existing resources,
   the producer must update all published ACLs that include that group.

2. Users learn about the groups they are in.

## Group Certificates

