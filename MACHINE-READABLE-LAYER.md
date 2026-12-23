# Machine-readable publication layer

**Status:** Implemented in this build (2026-12-23 pass)  
**Script:** `publish_machine.py`  
**Schema version:** `niph-fair/site-index/1.0`  
**Source of truth:** `data.json` — the PEP-FAIR-001 approved build export written by `build.py` (internal; not deployed)

---

## 1. Purpose

The exhibition has two representations of one research collection:

| Representation | Audience | Files |
|---|---|---|
| Interactive HTML | People | `index.html` (single self-contained page, hash routes) |
| Machine-readable layer | Agents, search tools, future publication surfaces | `site-index.json`, `site-index.jsonld`, `llms.txt`, plus the `#/data` view inside `index.html` |

Both come from the same publication-gated export. `publish_machine.py` reads **only `data.json`** and never opens the fair folder, so anything PEP-FAIR-001 excluded cannot enter the catalog, the JSON-LD graph, or `llms.txt`.

## 2. Outputs

| File | Purpose |
|---|---|
| `site-index.json` | Catalog of approved booths, files, prototypes, findings, and publications with stable IDs and explicit relationships. Catalog only — not a full-text dump. |
| `site-index.jsonld` | schema.org JSON-LD graph: `Organization`, `WebSite`, `DataCatalog`, one `ScholarlyArticle` per publication, one `CollectionPage` per booth, one `SoftwareSourceCode` per prototype. Also inlined in the `<head>` of `index.html`. |
| `llms.txt` | Concise navigation guide for AI agents: entry points, main routes, booths, publications, prototype list, and usage notes. Follows the `llms.txt` proposal as a convenience, not a standard. |
| `sitemap.xml` | Optional. Written only when `--base-url` is supplied to `publish_machine.py` (see §8). |

**Public deployment set:** `index.html`, `site-index.json`, `site-index.jsonld`, `llms.txt`, `MACHINE-READABLE-LAYER.md`. `data.json` and `archive.b64` stay internal: `data.json` is the approved build export with full text and provenance, and `archive.b64` is already embedded in `index.html`.

## 3. Generation order

```
python build.py            # filter the fair folder through PEP-FAIR-001; write data.json + archive.b64
python make.py             # regenerates the machine layer from data.json, embeds JSON-LD, writes index.html
python security_check.py   # index scope, executable-HTML scan, build-output check
python verify_build.py     # manifest, archive, index, policy, registry, machine layer, anchor
```

`publish_machine.py` can also be run on its own (`python publish_machine.py` or `python publish_machine.py --check`). `make.py` calls its generator so the sibling artifacts and the embedded JSON-LD cannot fall behind the archive.

## 4. Catalog schema

Top level of `site-index.json`:

| Key | Meaning |
|---|---|
| `schemaVersion` | `niph-fair/site-index/1.0` |
| `generated` | `data.meta.generated` (build timestamp) |
| `policy` | PEP-FAIR-001 id, version, policy file SHA-256, included file count, redacted document count |
| `source` | Export name (`data.json`), manifest digest and manifest file count; states the disclosure safeguard |
| `counts` | `booths`, `files`, `documents` (files with embedded text), `prototypes`, `findings`, `publications` |
| `idSchemes` | The identifier pattern for each entity type |
| `navigation` | Label + URL for each main application route |
| `booths` | Booth records |
| `files` | File records (the complete approved file set) |
| `prototypes` | Prototype records from `prototype-registry.jsonl` (as included in `data.json`) |
| `findings` | Finding records (`Results and Evidence.md`, `Analysis and Conclusions.md`, `results.txt` documents) |
| `publications` | Publication records for PDFs that cleared the publication rule |

### Stable identifiers

| Entity | ID | Notes |
|---|---|---|
| Booth | `booth:<number>` (e.g. `booth:09`) | 24 booths, `00`–`23` |
| File / document | `file:<path>` (evolves to the relative path from the fair root) | Unique per approved file; one record per file in `data.json → files` |
| Prototype | `prototype:<stable_id>` | Uses the registry's `stable_id`, not the prototype number; numbers can collide (six collisions are flagged with `numberCollision: true`) |
| Finding | `finding:<path>` | One record per finding document |
| Publication | `publication:<slug>` | Slug from the publication title (fallback: file stem), de-duplicated if needed |

Every `file` record carries: `id`, `path`, `name`, `extension`, `kind`, `bytes`, `modified` (UTC ISO-8601), `sha256` (source bytes at build time), `boothId` (or `null`), `hasText`, `url` (viewer route), `rawUrl` (relative path to the approved source file), and — when text is embedded — `publishedSha256`, the hash of the redacted published text.

`publishedSha256` is a different hash domain from `sha256` and is not a per-file redaction flag. `data.json` exports only the build-wide redaction count (`meta.publication.redacted`, surfaced as `policy.redactedDocuments`); per-file redaction status is not part of the approved export, so the catalog does not claim it.

### Relationships

- Booth: `files[]`, `prototypes[]`, `findings[]` (all ID references), `counts`, `hasReadme`, `status`, `statusLabel`, `theme`, `updated`, `url`. `counts` has `files`, `findings`, `prototypeFolders` (prototype folders on disk under the booth, mirroring `data.json → booths[].prototypes`), and `registryRows` (linked registry prototype rows, mirroring `data.json → booths[].registry` and `prototypes.length`). The `prototypes[]` relationship lists registry rows, not folders; rows flag `folderExists`.
- Prototype: one record per `prototype-registry.jsonl` row (all 81 rows at this build, including rows without a folder), with `boothId`/`boothLabel`, `folderExists`, `t1Declared`, `hasReadme`, `hasResults`, `hasLimitations`, `selfBootstrap`, `sourceSha256`, `resultsSha256`, `files[]` (files inside the folder), `findings[]` (findings inside the folder), `numberCollision` where applicable.
- Finding: `boothId`, `prototypeId` (longest matching prototype folder prefix; `null` for booth-level findings), `documentId`, `bytes`, `modified`, `excerpt`, `url`, `viewerUrl`.
- Publication: `title`, `authors[]`, `datePublished`, `status`, `subject`, `pages`, `words`, `bytes`, `sha256`, `excerpt`, `path`, `fileId`, `boothId`, `url`, `pdfUrl`, `viewerUrl`.

The traversal

`publication → file → booth → prototypes → findings → files`

is therefore explicit in the catalog without parsing prose or file names.

## 5. JSON-LD

`site-index.jsonld` is a JSON-LD 1.1 document with `@context: https://schema.org` and a `@graph`. Entity `@id`s are page-relative (`index.html#booth:09`, `index.html#prototype:<stable_id>`, `index.html#publication:<slug>`) so they resolve against the shipped page. The same graph is embedded in `index.html` as `<script type="application/ld+json">`; `make.py` escapes `</` as `<\/` when inlining so content cannot terminate the script element. `verify_build.py` extracts the embedded block, parses it, and compares it with `site-index.jsonld`.

## 6. Validation and verification

`publish_machine.py` validates before writing and refuses to write if any check fails:

- counts equal `len()` of the corresponding `data.json` collections;
- each booth's `counts.files`, `counts.prototypeFolders`, and `counts.registryRows` equal the matching `data.json → booths[]` summary, and `registryRows` equals the length of the linked `prototypes[]` list;
- IDs are unique across all entity types;
- the catalog's file ID set equals `data.json → files` exactly (no missing, no extra);
- every booth, prototype, finding, and publication reference resolves to an existing ID;
- the manifest digest equals `data.json → meta.manifest.digest`.

`verify_build.py` independently checks the generated artifacts against `data.json` (it does not import `publish_machine.py`): presence, parseability, counts, file-set equality, unique IDs, manifest digest, non-empty JSON-LD `@graph`, `llms.txt` entry points, embedded JSON-LD equality, and that **no path from the excluded-on-disk set appears in `site-index.json`, `site-index.jsonld`, or `llms.txt`**.

`publish_machine.py --check` compares the on-disk artifacts with a fresh in-memory projection of `data.json` without writing.

## 7. Disclosure safeguard

The rule from the proposal is structural:

> Nothing is made publicly discoverable until it has passed the publication protection layer.

`build.py` applies PEP-FAIR-001 and writes only included files to `data.json` / `archive.b64`. `publish_machine.py` has no access to the fair root: it opens `data.json` and nothing else. The verifier's excluded-path scan over all machine artifacts is the tripwire if that separation is ever broken.

Absolute local paths (the fair root and home directories) are replaced with `[local path redacted]` in the approved text and in publication metadata at build time. `publish_machine.py` refuses to write an artifact that still contains one, and `verify_build.py` scans every machine artifact for them independently.

No release authorization is implied by generating this layer. `PUBLICATION-EXCLUSION-POLICY.md` still governs what may leave the trust boundary; this layer is a projection of the same local build.

## 8. Limits and next steps

- **No per-entity static HTML pages yet.** The application uses hash routes (`#/booth/00`, `#/doc?path=...`). Crawlers that do not execute JavaScript cannot read those as separate documents. Generating `site/booths/<num>/index.html`, `site/prototypes/<stable_id>/index.html`, and `site/publications/<slug>/index.html` from the same `site-index.json` is the next step.
- **No `sitemap.xml` yet.** Sitemaps require absolute URLs and there is no recorded canonical deployment URL for the exhibition. `publish_machine.py --base-url <url>` will emit one, and the generator is ready; supplying the canonical URL is a deployment decision, not a research one.
- **Catalog, not corpus.** `site-index.json` describes each file and links to its viewer route; full document text remains in the internal `data.json → docs` and the embedded archive. It does not duplicate text into a second drift surface.
- **No authorization.** Generating machine-readable files does not publish the fair or authorize disclosure. The build is local and offline.
- **Snapshot, not signature.** The manifest digest is a snapshot; a coordinated rewrite of sources, manifest, and anchor is out of scope for `verify_build.py` (see `README.md` §Integrity).

---

*Implemented by an invited OpenCode session, 2026-12-23. Schema follows the direction in `Machine Readable idea -GPT.txt`.*
# Machine-readable publication layer

**Status:** Implemented in this build (2026-12-23 pass)  
**Script:** `publish_machine.py`  
**Schema version:** `niph-fair/site-index/1.0`  
**Source of truth:** `data.json` — the PEP-FAIR-001 approved public export written by `build.py`

---

## 1. Purpose

The exhibition has two representations of one research collection:

| Representation | Audience | Files |
|---|---|---|
| Interactive HTML | People | `index.html` (single self-contained page, hash routes) |
| Machine-readable layer | Agents, search tools, future publication surfaces | `site-index.json`, `site-index.jsonld`, `llms.txt`, plus the `#/data` view inside `index.html` |

Both come from the same publication-gated export. `publish_machine.py` reads **only `data.json`** and never opens the fair folder, so anything PEP-FAIR-001 excluded cannot enter the catalog, the JSON-LD graph, or `llms.txt`.

## 2. Outputs

| File | Purpose |
|---|---|
| `site-index.json` | Catalog of approved booths, files, prototypes, findings, and publications with stable IDs and explicit relationships. Catalog only — not a full-text dump. |
| `site-index.jsonld` | schema.org JSON-LD graph: `Organization`, `WebSite`, `DataCatalog`, one `ScholarlyArticle` per publication, one `CollectionPage` per booth, one `SoftwareSourceCode` per prototype. Also inlined in the `<head>` of `index.html`. |
| `llms.txt` | Concise navigation guide for AI agents: entry points, main routes, booths, publications, prototype list, and usage notes. Follows the `llms.txt` proposal as a convenience, not a standard. |
| `sitemap.xml` | Optional. Written only when `--base-url` is supplied to `publish_machine.py` (see §8). |

## 3. Generation order

```
python build.py            # filter the fair folder through PEP-FAIR-001; write data.json + archive.b64
python make.py             # regenerates the machine layer from data.json, embeds JSON-LD, writes index.html
python security_check.py   # index scope, executable-HTML scan, build-output check
python verify_build.py     # manifest, archive, index, policy, registry, machine layer, anchor
```

`publish_machine.py` can also be run on its own (`python publish_machine.py` or `python publish_machine.py --check`). `make.py` calls its generator so the sibling artifacts and the embedded JSON-LD cannot fall behind the archive.

## 4. Catalog schema

Top level of `site-index.json`:

| Key | Meaning |
|---|---|
| `schemaVersion` | `niph-fair/site-index/1.0` |
| `generated` | `data.meta.generated` (build timestamp) |
| `policy` | PEP-FAIR-001 id, version, policy file SHA-256, included file count, redacted document count |
| `source` | Export name (`data.json`), manifest digest and manifest file count; states the disclosure safeguard |
| `counts` | `booths`, `files`, `documents` (files with embedded text), `prototypes`, `findings`, `publications` |
| `idSchemes` | The identifier pattern for each entity type |
| `navigation` | Label + URL for each main application route |
| `booths` | Booth records |
| `files` | File records (the complete approved file set) |
| `prototypes` | Prototype records from `prototype-registry.jsonl` (as included in `data.json`) |
| `findings` | Finding records (`Results and Evidence.md`, `Analysis and Conclusions.md`, `results.txt` documents) |
| `publications` | Publication records for PDFs that cleared the publication rule |

### Stable identifiers

| Entity | ID | Notes |
|---|---|---|
| Booth | `booth:<number>` (e.g. `booth:09`) | 24 booths, `00`–`23` |
| File / document | `file:<path>` (evolves to the relative path from the fair root) | Unique per approved file; one record per file in `data.json → files` |
| Prototype | `prototype:<stable_id>` | Uses the registry's `stable_id`, not the prototype number; numbers can collide (six collisions are flagged with `numberCollision: true`) |
| Finding | `finding:<path>` | One record per finding document |
| Publication | `publication:<slug>` | Slug from the publication title (fallback: file stem), de-duplicated if needed |

Every `file` record carries: `id`, `path`, `name`, `extension`, `kind`, `bytes`, `modified` (UTC ISO-8601), `sha256` (source bytes at build time), `boothId` (or `null`), `hasText`, `url` (viewer route), `rawUrl` (relative path to the approved source file), and — when text is embedded — `publishedSha256`, the hash of the redacted published text.

`publishedSha256` is a different hash domain from `sha256` and is not a per-file redaction flag. `data.json` exports only the build-wide redaction count (`meta.publication.redacted`, surfaced as `policy.redactedDocuments`); per-file redaction status is not part of the approved export, so the catalog does not claim it.

### Relationships

- Booth: `files[]`, `prototypes[]`, `findings[]` (all ID references), `counts`, `hasReadme`, `status`, `statusLabel`, `theme`, `updated`, `url`. `counts` has `files`, `findings`, `prototypeFolders` (prototype folders on disk under the booth, mirroring `data.json → booths[].prototypes`), and `registryRows` (linked registry prototype rows, mirroring `data.json → booths[].registry` and `prototypes.length`). The `prototypes[]` relationship lists registry rows, not folders; rows flag `folderExists`.
- Prototype: one record per `prototype-registry.jsonl` row (all 81 rows at this build, including rows without a folder), with `boothId`/`boothLabel`, `folderExists`, `t1Declared`, `hasReadme`, `hasResults`, `hasLimitations`, `selfBootstrap`, `sourceSha256`, `resultsSha256`, `files[]` (files inside the folder), `findings[]` (findings inside the folder), `numberCollision` where applicable.
- Finding: `boothId`, `prototypeId` (longest matching prototype folder prefix; `null` for booth-level findings), `documentId`, `bytes`, `modified`, `excerpt`, `url`, `viewerUrl`.
- Publication: `title`, `authors[]`, `datePublished`, `status`, `subject`, `pages`, `words`, `bytes`, `sha256`, `excerpt`, `path`, `fileId`, `boothId`, `url`, `pdfUrl`, `viewerUrl`.

The traversal

`publication → file → booth → prototypes → findings → files`

is therefore explicit in the catalog without parsing prose or file names.

## 5. JSON-LD

`site-index.jsonld` is a JSON-LD 1.1 document with `@context: https://schema.org` and a `@graph`. Entity `@id`s are page-relative (`index.html#booth:09`, `index.html#prototype:<stable_id>`, `index.html#publication:<slug>`) so they resolve against the shipped page. The same graph is embedded in `index.html` as `<script type="application/ld+json">`; `make.py` escapes `</` as `<\/` when inlining so content cannot terminate the script element. `verify_build.py` extracts the embedded block, parses it, and compares it with `site-index.jsonld`.

## 6. Validation and verification

`publish_machine.py` validates before writing and refuses to write if any check fails:

- counts equal `len()` of the corresponding `data.json` collections;
- each booth's `counts.files`, `counts.prototypeFolders`, and `counts.registryRows` equal the matching `data.json → booths[]` summary, and `registryRows` equals the length of the linked `prototypes[]` list;
- IDs are unique across all entity types;
- the catalog's file ID set equals `data.json → files` exactly (no missing, no extra);
- every booth, prototype, finding, and publication reference resolves to an existing ID;
- the manifest digest equals `data.json → meta.manifest.digest`.

`verify_build.py` independently checks the generated artifacts against `data.json` (it does not import `publish_machine.py`): presence, parseability, counts, file-set equality, unique IDs, manifest digest, non-empty JSON-LD `@graph`, `llms.txt` entry points, embedded JSON-LD equality, and that **no path from the excluded-on-disk set appears in `site-index.json`, `site-index.jsonld`, or `llms.txt`**.

`publish_machine.py --check` compares the on-disk artifacts with a fresh in-memory projection of `data.json` without writing.

## 7. Disclosure safeguard

The rule from the proposal is structural:

> Nothing is made publicly discoverable until it has passed the publication protection layer.

`build.py` applies PEP-FAIR-001 and writes only included files to `data.json` / `archive.b64`. `publish_machine.py` has no access to the fair root: it opens `data.json` and nothing else. The verifier's excluded-path scan over all machine artifacts is the tripwire if that separation is ever broken.

No release authorization is implied by generating this layer. `PUBLICATION-EXCLUSION-POLICY.md` still governs what may leave the trust boundary; this layer is a projection of the same local build.

## 8. Limits and next steps

- **No per-entity static HTML pages yet.** The application uses hash routes (`#/booth/00`, `#/doc?path=...`). Crawlers that do not execute JavaScript cannot read those as separate documents. Generating `site/booths/<num>/index.html`, `site/prototypes/<stable_id>/index.html`, and `site/publications/<slug>/index.html` from the same `site-index.json` is the next step.
- **No `sitemap.xml` yet.** Sitemaps require absolute URLs and there is no recorded canonical deployment URL for the exhibition. `publish_machine.py --base-url <url>` will emit one, and the generator is ready; supplying the canonical URL is a deployment decision, not a research one.
- **Catalog, not corpus.** `site-index.json` describes each file and links to its viewer route; full document text remains in `data.json → docs` and the embedded archive. It does not duplicate text into a second drift surface.
- **No authorization.** Generating machine-readable files does not publish the fair or authorize disclosure. The build is local and offline.
- **Snapshot, not signature.** The manifest digest is a snapshot; a coordinated rewrite of sources, manifest, and anchor is out of scope for `verify_build.py` (see `README.md` §Integrity).

---

*Implemented by an invited OpenCode session, 2026-12-23. Schema follows the direction in `Machine Readable idea -GPT.txt`.*
