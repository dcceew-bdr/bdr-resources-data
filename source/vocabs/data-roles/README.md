# IDN Role Codes source

## Proposed BDR extension

BDR proposes [identifier authority](../../../resources/vocabs/items/data-roles.ttl) for the agent that governs an identifier system. The WA Museum issues the catalogue numbers represented by `WamNumber`. A contact, record provider or datatype author alone is insufficient evidence of this role.

The proposed 26th concept uses the shared namespace and is pending AGLDWG review. Keep this change in draft until the canonical IRI and definition are agreed. It is outside the original ISO collection. The BDR copy records the extension against the [upstream source revision](https://github.com/AGLDWG/data-roles/blob/cc4edc594717ac0a1438597c49282256e271a499/rdf/_vocabulary.ttl).

Propose the role in [AGLDWG/data-roles](https://github.com/AGLDWG/data-roles) by editing `rdf/_vocabulary.ttl`, reviewing `md/index.md` and regenerating the published files with `task build:python`. Once published, replace the BDR extension with the canonical Turtle, update the checksum and verify the role IRI in `datatypes.ttl`. The separate `bdr-reference-data-sync` harvester reads AGLDWG's publication directly. Check its next refresh for the same role.

## Canonical baseline

Before the extension, `resources/vocabs/items/data-roles.ttl` was a byte-for-byte copy of the RDF served on 18 November 2026 and rechecked on 30 December 2026 at <https://linked.data.gov.au/def/data-roles>. That IRI redirects to <https://agldwg.github.io/data-roles/vocabulary.ttl>.

The source identifies the scheme as **IDN Role Codes**, with 25 SKOS concepts and a CC BY 4.0 licence. Its 20 ISO-derived roles and five IDN additions have IRIs under `https://linked.data.gov.au/def/data-roles/`. Keep this scheme separate from the ISO RoleCode vocabulary already published by BDR: their concept IRIs differ.

SHA-256 of the copied Turtle file: `449e4d16b891d29a92b956fd4e16f4f5852ff7783a2ffd31a91a5cf28f1ae4da`.

The existing `vocabs/items/**/*.ttl` resource entry in `resources/manifest.ttl` includes this file in KGM sync. `resources/vocabs/_cat.ttl` registers the scheme in the Resources vocabulary catalogue. To update the copy, fetch the canonical IRI with `Accept: text/turtle`, review the RDF diff and provenance, then validate the manifest before syncing.
