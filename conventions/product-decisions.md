# Product decisions (the truths that stay)

The old decision records (ADRs) are gone: they were German and full of names that changed. What is still true is here, one short line each; the origin is named so the old text can be read in the git history of this repo (`git log --all -- conventions/decisions`). New decisions are a line on this page or on the core page, never a new decision file.

1. **P1 English only.** Documentation and texts are English (ADR 0011, in git history).
2. **P2 Licence and no paywall.** Every repo is `MIT OR Apache-2.0`; nothing is held back behind a paywall (ADR 0016 and ADR 0024, in git history).
3. **P3 Naming.** Names are speaking and generic (a program is what it does), with one name per thing across repo, crate and object; one place holds the truth about a name (ADR 0032, ADR 0055 and ADR 0087, in git history).
4. **P4 Ids.** Identifiers are UUIDv7 (ADR 0027, in git history).
5. **P5 Fonts.** Only fonts with free licences ship (ADR 0089, in git history).
6. **P6 Versions and releases.** Versions start at 0.0.1 and count up; releases go out by free ways only (ADR 0064 and ADR 0051, in git history).
7. **P7 Single-user mode.** A person who installs alone is the owner without any set-up; accounts come only when more people join (ADR 0090, in git history).
8. **P8 AI participants.** AIs are marked participants; an agent never becomes an admin; agents run in their own sandbox under their own system user (ADR 0054, ADR 0091 and ADR 0056 points 5-6, in git history).
9. **P9 Encrypted messages.** Only encrypted messages are sent; the program looks for an encrypted way. Incoming unencrypted mail is still an open question (ADR 0018, in git history).
10. **P10 Data needing protection.** Data that needs protection (GDPR article 9, business secrets) may be stored and MUST be marked as such (ADR 0029, in git history).
11. **P11 Federation.** Federation between instances follows OpenID Federation 1.0 as the direction; it is parked together with the outside connections (ADR 0035, in git history).
12. **P12 Identity provider.** We decide, the identity provider (Kanidm) is adapted to it; what it cannot do, we do; programs run without it (ADR 0047, principle only, in git history).
13. **P13 Persons and roles.** One person has many roles; roles follow standards where they exist and our own roles are defined the same way; trust is made visible (web of trust) (ADR 0052, in git history).
14. **P14 Contacts.** Contacts are profiles, always (ADR 0058, in git history).
15. **P15 Connecting.** People connect without a server; no way may depend on us as the operator; Bluetooth comes later; no AGPL transport (ADR 0059, in git history; iroh is only a candidate).
16. **P16 Vault.** Thieves may steal the data but can do nothing with it; there is one place for secrets and no program holds its own; a second unlock way is mandatory (ADR 0067, principle only, in git history).
17. **P17 Collaboration.** Working together is possible everywhere (the wish of ADR 0073, in git history; Loro was a draft choice, not a decision).
18. **P18 Groups.** A group has members, managers and an owner; there are three admin levels (all, all groups, each group itself); the person who installs is the first owner of the top group (ADR 0095 and ADR 0056 point 1, in git history).
19. **P19 Person first.** Rights are given in advance, sharing is a view, reach means a human knowing; OAuth and SCIM are mandatory for programs (ADR 0102, in git history).
20. **P20 Digital forgetting.** The vault forgets by destroying keys; the defaults depend on the kind of data; forgetting can be switched off completely; a backup is allowed (ADR 0108, in git history).
