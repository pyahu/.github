# Writing for Pyahu

How every Pyahu site, README and guide is written. It applies to pyahu.io, the project sites and
their documentation, in English and in Brazilian Portuguese.

## Who reads it

Developers and tech leads, often reading in their second language, often in the middle of a problem.
They want to know what something does, whether it fits their case and what to type next.

## Seven rules

1. **Start with the reader's need.** A guide or a troubleshooting page starts from what the reader sees
   ("the pod restarts with OOMKilled"), then the cause, then the fix. A product introduction starts with
   what the product does and who it helps.
2. **One idea per sentence.** Short sentences, active voice, "you" for the reader.
3. **Say what exists today.** Name the version or the date when it matters. Mark plans as plans.
   No superlatives, no invented numbers, no "simply", "just" or "easy".
4. **Show it.** When the reader has to do something, give the command, the file or the setting, ready
   to copy.
5. **Explain a term the first time** it appears on a page, or link to where it is explained.
6. **Cut words, not information.** A shorter text must still carry every fact, limit and caveat.
7. **Keep one source for each fact.** Landing pages and READMEs may repeat a short product summary and the
   essential setup; keep those consistent with the project's own docs and link to them for detail.

## Pyahu in one line

"A development suite that brings good practices, automation and AI into your team's everyday work." The
public name is Pyahu; "platform" appears only in the pyahu.io logo.

## Names

Use the full name in a product's own introduction and the first time on a page, the short name after that.
Cards, menus and diagrams that already sit inside Pyahu may use the short names. Never shorten Pyahu CLI to
"Pyahu", and do not add "Pyahu" to Open Cluster Foundation.

| Full name | Short name | What it is |
| --- | --- | --- |
| Pyahu | Pyahu | The company and the platform |
| Pyahu Community | Community | The open source projects |
| Pyahu Enterprise | Enterprise | Adoption with the Pyahu team, and Cloud |
| Pyahu Toolchain | Toolchain | Developer tools managed by mise |
| Pyahu CLI | CLI | Local services on k3d and kubectl access to Pyahu Cloud; the command is `pyahu` |
| Pyahu Initializer | Initializer | Production guides for Spring Boot and the project generator |
| Pyahu Line | Line | From a refined ticket to a reviewed pull request |
| Open Cluster Foundation | OCF | Kubernetes foundations, OCI today |
| Pyahu Cloud | Cloud | Managed operation, in Pyahu's cluster or the customer's through the Pyahu Kubernetes Operator |

Write third-party names as their owners do: Spring Boot, Next.js, Kubernetes, PostgreSQL, OpenTelemetry,
GitHub Actions, Linear, mise, k3d, OCI, OIDC. Keep configuration identifiers apart from product names: the
CLI's `redis` service runs Valkey, so write "Valkey (Redis-compatible, service key `redis`)".

## Status

| Status | English | Português |
| --- | --- | --- |
| Released and usable | Available | Disponível |
| Usable, still changing | Public preview | Prévia pública |
| Released for one provider | OCI available | Disponível para OCI |
| Not usable yet | Coming soon | Em breve |
| Offered with the Pyahu team | Guided adoption | Adoção acompanhada |

Current status of each product: Toolchain and CLI, Available. Initializer, Public preview, for both the
guides and the generator. Open Cluster Foundation, OCI available. Line, Coming soon. Cloud, Guided adoption.
Use the same status on every site.

"Draft" is not a product status: it marks an Initializer guide with no tested step.

A status word starts with a capital letter when it stands alone, as on a card, and is lowercase inside a
sentence.

## Addresses

| What | Address |
| --- | --- |
| Platform | https://pyahu.io |
| Community guides index | https://pyahu.io/guides |
| Toolchain | https://toolchain.pyahu.io |
| CLI | https://cli.pyahu.io |
| Initializer guides | https://initializer.pyahu.io |
| Project generator | https://start.pyahu.io |
| Open Cluster Foundation | https://ocf.pyahu.io |

## Portuguese

Write the Portuguese page as a Brazilian developer would, not as a translation of the English one. Use
"você". Keep the English terms Brazilian developers use every day, such as deploy, pull request, cluster,
pod, build and commit. Translate everything else.

## Format

- Headings in sentence case: "Choose profiles", not "Choose Profiles".
- Numbered lists for steps the reader follows in order; bullets for everything else.
- Commands in code blocks that run as written. Placeholders look like `<name>`.
- Prefer a comma, a colon or a full stop to a dash. The Initializer guides use no em or en dashes at all.
