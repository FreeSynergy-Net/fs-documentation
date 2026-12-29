# Stability promise

What FreeSynergy promises about versions from V1 on. Before V1 nothing is promised: a version below 1.0.0 may change anything.

Status: draft. One point (section 5) waits for the owner's confirmation.

## 1. The rule

A released version never changes its meaning. Anything that can make a user of it stop working is a **breaking change**. A breaking change only comes in a **major** version, and in ONE step with everything that uses it: there is no deprecated copy of the old shape, no adapter and no old and new side by side.

## 2. What the promise covers

1. **Rust crates (the public API).** Minor: new items, new optional behaviour. Major: removing or renaming an item, a changed signature or type, a new public field of a public struct or a new variant of a public enum that is not marked `#[non_exhaustive]` (code that builds the struct or matches the enum breaks), a new trait method without a default body, a new supertrait, a lost `Send` or `Sync`, a higher minimum Rust version, a changed default of a feature.
2. **The written formats** (`fsp` sheets, `fsw` workflows, `fst` themes and tokens) **and the wire formats** (the door protocol, packages, the index). Our readers refuse keys they do not know, so the promise runs backward: inside a major, an old file stays valid for every newer reader. A file that uses a new key may need a newer reader; an older reader refuses it with a clear "needs reader of at least version x" fault, there is no forward promise. Minor: a new key, a new fault code for a new case. Major: removing or renaming a key, a key that changes meaning, a stricter reader (a file that was accepted is refused), a fault code word that is renamed or changes meaning (the code words are part of the API). Exception for security: a reader or a right may become stricter in a patch or minor version when the old acceptance was a security hole; the release note says so.
3. **Command words** of a module (the `commands.toml`): the key, the parameters with their types, the shape of the result and the rights. Minor: a new word, a new optional parameter. Major: anything else.
4. **Form contracts and references:** the block, parameter and slot names that a description uses, and the text and icon names a description refers to. Renaming or removing one is major.
5. **Rights.** Narrowing what a caller may do is major. Widening it is a minor change, but it is security class: it is reviewed twice and named in the release note.
6. **Stored data:** the columns a module stores and their meaning. A change that needs a migration is major, and the migration ships in the same release.
7. **The tool's commands that other repositories call in CI:** workflow input names, the subcommands of the tool and the meaning of their exit codes. Minor: a new command, a new optional flag. Major: a removal or a changed exit code meaning.

## 3. What is not promised

Internal (not `pub`) items and test helpers, log text, the wording of help texts, the order of output lines, speed, everything behind a feature named `unstable-...`, and every version below 1.0.0.

## 4. How it is kept

1. The release notes of a major name every breaking change and every consumer that moved in the same step.
2. A check compares the public surface of a crate between the last tag and the release and refuses a minor or patch version with a breaking change.
3. The readers keep the test files of the previous major, so that what was accepted stays accepted inside a major.

## 5. Confirmation pending

Before V1 there is no promise to keep data of a pre-release (no migration is required). After V1, stored data is the people's data: a breaking change is a major version and its migration ships in the same release. This reading awaits the confirmation of the owner.
