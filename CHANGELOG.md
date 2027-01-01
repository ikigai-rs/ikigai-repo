# Changelog

## Unreleased

- Git reads never fetch missing promisor objects, including with Git versions older than 2.45.

## 0.8.1

- PR diffs preserve raw bytes and work with gh versions that require the escape-sequence flag,
  while remaining compatible with older gh versions.

## 0.8.0

- Moved to ikigai-core 0.5.7 (the core 0.5 cascade, ledger #4611); 0.5.7 turns clean reuse on
  by default. Core's types are in this crate's API, so a consumer on core 0.4 cannot mix them
  with this release: a minor bump. This crate does not use `Invocation::time_left`, the one
  behavior change since core 0.4. No output text changes.
- Tests run on ikigai-conformance 0.16.0, its release on core 0.5.7.

## 0.7.2

- Optional arguments now refuse invalid values instead of silently selecting defaults; callers
  sending unreadable values must correct them. Requires ikigai-core 0.4.3. No persisted state changes.

## 0.7.1

- Git reads no longer start programs a repository's own configuration names (ledger #3990).
  Every git run, and every git gh runs, now sets `core.fsmonitor=false` and
  `core.hooksPath=/dev/null` in the command scope (after any `GIT_CONFIG_COUNT` entries the
  host passes), beside `safe.bareRepository=explicit`. Before this, `urn:repo:status` ran a
  repository's `core.fsmonitor`, and on a stat-dirty index fired its `post-index-change`
  hook, in submodules too. Every facade is a read; there is no write facade, so no hook that
  should run is turned off. A filter driver chosen by `.gitattributes` still runs when status
  rehashes a stat-dirty file: the repository names it, so no fixed key turns it off.

## 0.7.0

- Re-pin to ikigai-core 0.4.0 (scope opacity, structured denials; the core 0.4.0 cascade,
  epic #3893). `Error::Denied` now carries core's `Denial`, so this crate's refusals are built
  from the same messages as before; their text does not change. Core's types are in this
  crate's API, so a consumer on core 0.3 cannot mix them with this release: a minor bump.
- Tests run on ikigai-conformance 0.15.0, its release on core 0.4.0.

## 0.6.0

- The exec split (ledger #3818): every git facade (`urn:repo:status`, `urn:repo:log`,
  `urn:repo:show`, `urn:repo:branch`, `urn:repo:{repo}:object:sha:{sha}`) declares and
  enforces `urn:cap:exec:read:git` instead of `urn:cap:exec:git`, and every `urn:repo:pr:*`
  facade declares and enforces `urn:cap:exec:read:gh` instead of `urn:cap:exec:gh`. The
  old spellings are refused with a typed `Denied`. The declared contract changes, so
  this is a minor bump: grants and hosts that named the old scopes must name the new ones.
- `urn:cap:exec:write:git` is reserved for a future `Sink` facade. Nothing declares it.

## 0.5.1

- `urn:repo:log` frames each record with NUL-terminated fields, so an author name containing the
  old separator no longer shifts the date and subject; `path=` is anchored at the repository root
  (a call from a subdirectory returned an empty log) while keeping pathspec magic (ledger #3447).
- Refuse bare repositories git would adopt from `dir=` (`safe.bareRepository=explicit` for git
  and for the git gh runs). Tracked files inside a served repository could spell one, with its
  own `core.fsmonitor` command (run by `urn:repo:status`) or a `commondir` naming a repository
  outside every root (read by `urn:repo:log` and `urn:repo:show`) (ledger #3487).
- Remove `GIT_DIR` and the other repository-selecting variables from every child's
  environment, so an inherited one cannot replace `dir=`; git no longer receives the host's
  GitHub tokens.
- The `pr:*` facades refuse a `repo=` that is not `owner/name` with typed `InvalidArgument`.
  gh read `HOST/OWNER/REPO` and connected to that host.

## 0.5.0

- Add `urn:repo:{repo}:object:sha:{sha}`: whether a repository holds a git object by its full
  SHA (40 or 64 hex digits), its type (commit, tree, blob, tag) and, for a blob, the commit that
  introduced it and its path there. Under `urn:cap:exec:git`; a present answer never expires and
  hangs on the repository's object-history thread; an absent one is `NotFound`. For gonk's links
  from commit and blob IRIs into code (ledger #3204, #3198).
- Add `urn:repo:show` (`dir`, `rev`, `path`): a file's exact bytes at a commit,
  under `urn:cap:exec:git`, confined to the roots like every `dir=`. A rev that
  names no commit and a path that is not a file at that commit answer typed
  `NotFound`; a git failure stays an `Endpoint` error, so it never reads as a
  miss. This is the read `ikigai-name`'s as-of binding (`repo_history`) calls.

## 0.4.0

- Re-pin to `ikigai-core` 0.3.0, the scoped content store (ledger #2965), and
  `ikigai-conformance` 0.14.0 in tests. Core's types are in this crate's public
  API, so this is a minor bump. This crate calls neither `ContentStore::put` nor
  `put_replay`, and no output changes.

## 0.3.2

- Confine an explicit `urn:repo:list` `root=` to the host-configured repository
  roots after resolving symlinks and `..`. Preserve the host-selected default
  (`IKIGAI_REPO_ROOT`, else `~/git-personal`) when `root=` is omitted.

## 0.3.1

- Stream `urn:repo:log` (text and JSON) and `urn:repo:pr:diff` through
  `Endpoint::invoke_body` as one-shot bodies under the run's byte budget.
- Read stdout on demand, retain bounded stderr, and kill and reap the direct
  child when the body is dropped. Overflow and unsuccessful exits end the
  stream with an error item.
- Preserve the bytes `invoke` implementation and its per-pipe 8 MiB bound.
