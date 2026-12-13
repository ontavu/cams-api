# cams-api

Read [README.md](README.md) first: it says what the contract holds, in which languages,
and how each is consumed. This file holds the rules for changing it;
[The documents here](#the-documents-here) says which of the two owns what.

## Commands

```sh
ci/check.sh     # everything CI checks, both languages
```

Run it in the image of `ci/Dockerfile`, because that image's `protoc` is the one whose
version is stamped into the committed Go bindings:

```sh
docker build -t cams-api-ci ci
docker run --rm --user "$(id -u):$(id -g)" -e HOME=/tmp -v "$PWD:/w" -w /w \
    cams-api-ci ci/check.sh
```

`--user` runs the checks as the owner of the checkout: as root, git refuses the repository
as somebody else's and `ci/check.sh` dies on its first `git status`, and whatever the run
wrote, `.git` included, would be root's. Without a command, and with `-it`, the same `docker run` opens a shell in the image.
`.github/workflows/ci.yml` runs these two commands. It builds the image on every run rather
than pulling one, so a change to `ci/Dockerfile` is checked by the run of that change. Add a
check to the script, never to the workflow alone; the one exception is the release's
comparison of the tag with the CMake version, which needs a tag and so lives in
`release.yml`.

The Ubuntu release `ci/Dockerfile` starts from is what pins that `protoc`: moving to
another one means regenerating `pb/` in the same commit.

## `hub.proto` is the source of truth

Both ends of every wire are generated from that single file, which makes it the most
expensive file in the project to get wrong. The only other place the two languages meet
is `wire/`, which C++ cannot import and spells by hand: it is contract on the same terms,
for the reason its package comment gives -- a key spelled differently on one side compiles
everywhere and fails at runtime.

1. **A protocol change starts in `hub.proto`, never in generated code.** Editing
   `pb/*.pb.go` by hand is always wrong: the next generation silently reverts it, and the
   two languages drift apart.
2. **Regenerate the Go bindings in the same commit, and never commit the C++ ones**
   ([the README](README.md#c) says why). `ci/check.sh` fails when the committed Go
   bindings no longer match the schema.
3. **Field numbers are the contract, field names are not.** Renaming a field costs nothing
   on the wire; renumbering one, or recycling a retired number, breaks every deployed agent.
   `reserved` what you retire.
4. **Agents and hub are upgraded separately.** Assume a version skew of at least one
   release in both directions, and add fields rather than repurposing them.

### Regenerating the Go bindings

```sh
GOBIN="$PWD/.bin" go install tool      # the two plugins, at the versions go.mod pins
PATH="$PWD/.bin:$PATH" go generate ./...
```

Run them in a shell in the image of `ci/Dockerfile` -- the `docker run` of
[Commands](#commands), with `-it` and no command -- for the reason given there.
`go generate` runs the directive in `pb/doc.go`, which is where the `protoc` command line
is.

One trap:

* **The generator and the runtime must move together.** A newer `protoc-gen-go-grpc` emits
  code that needs `grpc.SupportPackageIsVersion9` and the generic stream types, and the
  `google.golang.org/grpc` that `go.mod` pins has neither. Regenerating with newer plugins
  therefore requires bumping the runtimes in `go.mod` in the same change, or the module
  stops compiling. That is why the plugins are `tool` directives in `go.mod` rather than
  whatever is on `PATH`: each is pinned by the module graph, and `protoc-gen-go` lives in
  the module of the protobuf runtime, so pinning it pins that runtime too.
  `protoc-gen-go-grpc` is a module of its own, and moves the grpc runtime only as far as its
  own `go.mod` requires, which is why the pair is bumped by hand.

## Releases

A release is a tag, `vX.Y.Z`, and it names both languages at once:

1. Set `project(cams-api VERSION X.Y.Z ...)` in `CMakeLists.txt`, and commit.
2. Tag `vX.Y.Z` and push the tag. `.github/workflows/release.yml` runs `ci/check.sh`,
   refuses a tag that disagrees with the CMake version, and creates the release. The release
   carries the source asset [the README names](README.md#versions), built with
   `git archive`, and its `.sha256`.

When the release run of a tag fails for a reason outside the tag -- the CI image, a
runner -- start the **Release** workflow by hand from the Actions tab, with that tag as
input. It runs the workflow, and builds the image from `ci/Dockerfile`, as they are on the
branch it is started from, against the content of the tag. So the fix lands on `main`, and
the tag stays where it is.

**Never move or recreate a tag, and never replace an asset.** The Go checksum database
remembers the first content it saw for a version, and whoever builds from the asset pins
its hash, so a changed release fails everywhere that already used it. A mistake is fixed by the next
version.

A change that breaks the contract is a new major version, and what that does to a
consumer is [in the README](README.md#versions).

## Licence header on every source file

Every source file -- Go, C++, the schema and the CMake files -- starts with:

```
Copyright (c) 2022-2024 The authors (see the AUTHORS file)

This Source Code Form is subject to the terms of the Mozilla Public
License, v. 2.0. If a copy of the MPL was not distributed with this
file, You can obtain one at https://mozilla.org/MPL/2.0/.
```

in that file's comment syntax. The header is Exhibit A and nothing more. **Never add
Exhibit B** ("Incompatible With Secondary Licenses"): leaving it out is what keeps this
module compatible with the GNU licences, the AGPL included, as Secondary Licenses
(section 3.3). The generated `pb/*.pb.go` carry the header too, because `hub.proto` does and protoc
copies its leading comment. They say which generator produced them from which input,
which is a fact about the build, not attribution. In Go, keep a blank line between the
notice and `package`, or Go takes the licence for the package's doc comment.

The files that only check and release this repository, under `ci/` and `.github/`, carry
none: they say how the code is checked, not what it is.

## Attribution: `Assisted-By`, never `Co-Authored-By`

A model is a tool, not an author. Work an assistant helped with ends its commit message,
and its pull request description, with one line: `Assisted-By: Claude Code`,
`Assisted-By: Codex`, and so on.

- **The tool, not the model.** Model names change every few months; the tool is what was
  actually run.
- **No address**, and no `Co-Authored-By`. Git and GitHub read that trailer as a person.
  In a copyleft project the authors are the copyright holders, and they are listed in
  `AUTHORS`.
- **Nothing in the sources.** No `// generated by <model>`, and no model name anywhere.

## What may be imported

The gRPC and protobuf runtimes, and nothing of `github.com/ontavu`: the contract is a leaf.
`go list -deps ./... | grep ontavu` lists only this module.

## The documents here

* **The README is what the contract is and how to consume it; this file is how to change
  it.** A fact lives in the one that owns it and is linked from the other: the README does
  not say what a change must not do, and this file does not say how a consumer builds.
* **They name what this repository is, and what it depends on: never what depends on it.**
  A consumer's files, build and procedures are that consumer's to document, and a mention
  of them here is wrong the day they move. This holds for comments as much as for these
  two files. The parties of the protocol -- agents, hub, control plane, data plane,
  viewers, the proxy in front of the hub, and the persons who call it -- are not consumers
  but the contract's own vocabulary, which `hub.proto` is written in.
