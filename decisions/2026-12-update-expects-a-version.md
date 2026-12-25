# An update that expects the version its sender read

* **Status:** Draft
* **Last Updated:** 2026-12-23
* **Objective:** Let a client ask the atServer to store an update only if the
record is still at the version the client read.

## Context & Problem Statement

A client often reads a record, works on what it read, and writes the result
back. An `update` replaces what is stored, so when two clients do this at the
same time the later write replaces the earlier one, and neither is told.

Clients work round this today with a lock: a short-lived immutable record that
the atServer refuses to create twice. The lock is a second record beside the
one it guards, held for a time the holder has to guess, and the atServer does
not look at it when the guarded write arrives.

Every record on an atServer already carries a `version` that the atServer
sets: 0 when the record is created, and one more for every write of it. The
atServer returns it in the metadata of `llookup:meta` and `llookup:all`.

## Goals

* A client can ask that an update be stored only if the record's version is
  still the one it read, or only if there is no record.
* The atServer decides at the record, at the moment of the write. No lock,
  second record or client's clock takes part.
* A client can tell this refusal from every other.
* A client can tell, before it relies on the condition, whether an atServer
  honours it.

### Non-goals

* A condition on `update:meta` or `delete`.
* A condition across several records.

## Considered Options

* ### Option 1 - Keep the lock

  Rejected. However the lock is sized, the atServer does not check it when
  the guarded write arrives.

* ### Option 2 - Lock and write in one `batch` that stops at a failure

  Rejected for a client that must read, or do other work, between taking the
  lock and writing. It stays right for a write that can follow its lock at
  once.

* ### Option 3 - Expect a hash of the stored value

  Rejected. The atServer stores no hash, so it would compute one for every
  conditional update, and a hash ignores a change to the record's metadata.

* ### Option 4 - Expect the version

  Chosen. The atServer already holds the version and already reads it when it
  stores an update, so the check is one comparison.

## Proposal Summary

`update` takes an optional `expect`, naming either `none` or a version. The
atServer stores the update only if there is no record, for `none`, or the
record is at that version. Otherwise it leaves the record as it was and
answers with a new error code. An atServer lists the capability in `info` as
`update.expect`.

## Proposal in Detail

### Grammar

In ABNF ([RFC 5234](https://www.rfc-editor.org/rfc/rfc5234), with the `%s` of
[RFC 7405](https://www.rfc-editor.org/rfc/rfc7405) for a string that is
matched exactly), where `nc`, `metadata`, `key` and `value` are what the
positional form of `update` takes today:

```abnf
update   = %s"update" [ nc ] [ ":expect:" expected ] metadata ":" key SP value
expected = "none" / version
version  = "0" / ( %x31-39 *14DIGIT )
```

```text
update:expect:none:public:__nskey.wavi@alice <value>
update:expect:3:public:__nskey.wavi@alice <value>
```

`expect` and `none` are read in either letter case, as an ABNF string is. A
version has no leading zero and at most 15 digits. `expect` comes before the
metadata, because it is about the record the update meets and not about the
one it stores; every metadata token an update takes today can follow it. An
`expect` this grammar does not allow is a syntax error, `AT0003`, and nothing
is stored.

Only the positional form takes `expect`. `update:json:` does not: an atServer
ignores a JSON field it does not know, and a condition must never be ignored.
An update of `privatekey:at_pkam_publickey` takes no `expect` either: the
atServer stores no record under that name whose version it could check. An
`expect` on it is a syntax error too, `AT0003`.

### The version

A record's version is a whole number that only the atServer sets. It is 0
when the record is created, and every write of the record adds one, whoever
makes it and whether or not it changes anything: an `update`, an
`update:meta`, or a write the atServer makes itself.

The version to expect is the one the atServer returned for the record. A copy
of the record held anywhere else, in a client's own store or in another
atServer's cache, counts its own writes, and its number is not this one.

A record that is deleted, or that expires, and is then written again is a new
record, and its version starts again at 0. So an expected version holds for
whichever record is under the key at that version, including one written
since the sender read. A client that takes a record that expires, such as a
lease, takes it with `expect:none` every time, and never renews it with an
expected version.

### What the atServer checks

* `expect:none`: there is no record under the key. A record whose expiry has
  passed counts as no record, whether or not the atServer has removed it yet.
  A record that is not yet available counts as a record.
* `expect:<version>`: there is a record under the key, its expiry has not
  passed, and its version is that number.

The atServer first makes every check that `update` makes today, so an update
it would refuse anyway is refused as it is today: `expect:none` for a key
that holds an immutable record is answered as any update of that record is.
It then checks the condition and stores the update as one step. No other
write, `delete` or expiry of that record takes effect between the two.

The condition is the sender's own check. An update sent later without
`expect` replaces the record as it always has.

### The reply

When the condition holds, the reply is what `update` gives today, and the
record's version is then 0 for `expect:none` and one more than expected
otherwise.

When it does not hold, the record is left as it was, nothing is notified, and
the reply is an error with code `AT0036`. The connection stays open. The
reply does not say what the record is now; the client reads it.

Inside a `batch`, a refused update is an entry with that error code.

### Advertising it

An atServer that honours `expect` lists `update.expect` in the `features` of
its `info` reply, and a client sends `expect` only to an atServer that lists
it. An atServer as released today does not know `expect`, refuses the command
as a syntax error, `AT0003`, and stores nothing.

### Expected Consequences

* Every atServer implementation reads `expect`, makes the check and the write
  one step against every other writer of the record, answers `AT0036`, and
  lists `update.expect`.
* at_commons reads `expect` with a function of its own and leaves its `update`
  pattern as it is, so a reader that has not taken the function still refuses
  the command. It also gains the builder's `expect`, the error code and its
  exception, the feature name, and `version` on the metadata of a record read
  from the atServer.
* at_client can publish a namespace key or a signing root with `expect`, sent
  straight to the atServer, and that publish is exclusive among clients that
  all send it. A client whose publish is refused reads what is published and
  decides again.
* What else at_client does under its mint locks, and whether a lock stays to
  save that work for a client that would be refused, is decided in at_client.
* `enroll:link` keeps its own `expect`, which is unchanged.
