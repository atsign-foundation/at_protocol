# An ordered batch that can stop at its first failure

* **Status:** Draft
* **Last Updated:** 2026-12-23
* **Objective:** Make `batch` run a fixed set of verbs in order, and let a
client ask it to stop at the first command that fails.

## Context & Problem Statement

`batch` carries a list of commands in one request:

```text
batch:[{"id":1,"command":"update:..."},{"id":2,"command":"delete:..."}]
```

and answers with one entry per command:

```text
data:[{"id":1,"response":{...}},{"id":2,"response":{...}}]
```

Today at_client uses it to push sync changes, to look up the namespace keys
of several namespaces at once, and to store a record together with a
notification about it. What a batch may carry isn't specified, so a client
can't rely on a `lookup` or a `notify` working inside one on every atServer
implementation. A failed command is recorded and the batch carries on.
Older atServers also left a command that matched no verb, or failed with no
error code, out of the reply.

Some of what a client does needs one command to succeed before the next is
run: a notification about a record should go only when the record was
stored, and a write under a lock only when the lock was taken. Today that
takes a round trip per step, or a batch whose second command runs whatever
became of the first.

## Goals

* A batch can carry `lookup`, `llookup`, `plookup`, `notify`, `update` and
  `delete`, on every atServer implementation that advertises it.
* Its commands run in the order given.
* A client can ask a batch to stop at the first command that fails, so one
  request can carry a step and what depends on it.
* Every command in a batch gets an entry in the reply.
* `notify:all` is deprecated in favour of a batch of `notify` commands.

### Non-goals

* Transactions. Commands that ran before a failure stay done.
* Any other verb in a batch, including the other `notify` variants.

## Considered Options

* ### Option 1 - Keep sending one request per step

  Rejected, as it keeps a round trip for every step that must succeed before
  the next.

* ### Option 2 - Specify batch, and add a flag to stop at the first failure

  Fix what a batch can carry and the order it runs in, add a bare flag that
  stops it at the first failure, and advertise both in `info`.

## Proposal Summary

Option 2. A batch carries `lookup`, `llookup`, `plookup`, `notify`, `update`
and `delete`, and runs them in order. A bare `abortOnFailure` flag stops it at
the first command that fails, and the commands after that one are not run.
An atServer advertises this as `batch.abortOnFailure` in the `features` list
described in
[Ephemeral notifications and explicit expiry](2026-10-ephemeral-notifications-and-explicit-expiry.md).
`notify:all`, which nothing uses, is deprecated in favour of a batch of
`notify` commands.

## Proposal in Detail

### Grammar

```abnf
batch-command    = %s"batch:" [ abort-on-failure ":" ] entries
abort-on-failure = "abortOnFailure"
entries          = begin-array [ entry *( value-separator entry ) ] end-array
entry            = object
```

This is ABNF ([RFC 5234](https://www.rfc-editor.org/rfc/rfc5234), with the
`%s` of [RFC 7405](https://www.rfc-editor.org/rfc/rfc7405) for a string that
is matched exactly). `begin-array`, `end-array`, `value-separator` and `object`
are JSON's own rules, from
[RFC 8259](https://www.rfc-editor.org/rfc/rfc8259). A command ends at its
first line feed, so the list holds none, though JSON would allow one between
its tokens.

`abortOnFailure` is a bare flag: present means stop at the first failure,
absent means run every command. Its ASCII letters are read in either case, as
an ABNF string's are, and no other character stands in for one of them;
`batch:` itself is matched exactly, as it is today. `entries` is the list of
`{"id": <int>, "command": "<command>"}` objects that `batch` takes today.

The flag starts with a letter and a list never does, so the two cannot be
mistaken for each other. Any other text in the flag's place is not a list, and
the atServer refuses the whole batch as it refuses any batch that is not one.

The other verbs' grammars are regular expressions that each reader compiles.
`batch` is not given one for its flag, for two reasons:

* The flag's letter case would depend on how each reader compiled the pattern.
* A reader that took up a changed pattern before its handling of the flag
  would accept the flag and not act on it. Read as above, a flag that is not
  recognised stays in front of the list, and the batch is refused.

### What a batch may carry

`lookup`, `llookup`, `plookup`, `notify` (the plain verb, not `notify:list`,
`notify:status`, `notify:fetch`, `notify:remove` or `notify:all`), `update` and
`delete`. The atServer checks every command before running any, and refuses
the whole batch, naming the first command it won't run, when one is outside
that set. Each command is authorized as it would be if sent on its own over
the same connection.

### Order

Commands run one at a time, in the order of the list. Each finishes, its
write included, before the next starts.

### Stopping at the first failure

A command fails when its reply is an error. With `abortOnFailure`, the batch
stops after the first failure, and the commands after it are not run. Without
it, the batch runs every command, as today.

### The reply

The reply has one entry per command, in the order of the list. A command that
ran has its reply, data or error, under `response`. A command that was not run
because an earlier one failed has `"skipped": true` and no `response`:

```text
data:[{"id":1,"response":{...error...}},{"id":2,"skipped":true}]
```

### Taking a lock in one request

A client puts the lock first and the writes it guards after it (shown wrapped;
on the wire it's one line):

```text
batch:abortOnFailure:[
  {"id":1,"command":"update:ttl:30000:immutable:true:_lock.ns@alice <holder>"},
  {"id":2,"command":"update:..."}]
```

When another enrollment holds the lock, the first command fails and nothing
else runs. When it succeeds, the guarded writes follow in the same request,
with no round trip between taking the lock and acting under it.

This serves a write that can follow its lock at once. at_client's
namespace-key and signing-root mints are not that: between lock and write,
each reads what is published, and the namespace-key mint also sends the new
key's private half, sealed, to each enrollment that is to hold it, before it
publishes. The flag does not make their publish exclusive. That would take a
condition on the write itself, which this record does not cover.

### notify:all

`notify:all` is unused legacy. A batch of `notify` commands does what it was
for, carrying a notification to each of many recipients in one request, and
gives each recipient its own metadata, which `notify:all` can't. So
`notify:all` is deprecated: an atServer lists it in `info` as `notify.all` with
status `Deprecated` while it still accepts it, and as `Retired` once it
refuses it.

### Expected Consequences

* at_commons reads a batch command with a function that splits off the flag
  as the grammar above has it, writes one with a builder, and carries the
  reply's `skipped` field. Its pattern for `batch` does not change and is not
  what reads a command: a reader that still matches it refuses a batch that
  carries the flag.
* Every atServer implementation checks a batch against the six verbs before
  running it, runs it in order, honours `abortOnFailure`, gives every command
  an entry, and lists `batch.abortOnFailure` in `info`.
* at_client uses the flag only where its atServer lists the feature. A step
  that must succeed before the next can share one request with it when
  nothing else comes between them, which rules out the mints, as above.
* One request can carry a notification to each of many recipients, as a batch
  of `notify` commands.
* at_commons marks `notify:all`'s grammar and builder deprecated, and every
  atServer implementation lists `notify.all` as `Deprecated`, then `Retired`
  when it stops accepting the verb.
