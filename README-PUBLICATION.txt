Fair Exhibition — public build
Generated: 2026-12-23T06:40:18+00:00
Build manifest digest: fb0a119b8e0856aff82f70828757d40fddb983e6ef811a1af235e838c7e63586

What this is
A self-contained static exhibition (index.html). Open it in any browser; it makes no network requests.

What is included
346 indexed fair files (345 with embedded searchable text), rendered into the page, plus the generated machine-readable layer (site-index.json, site-index.jsonld, llms.txt; JSON-LD is also embedded in index.html). Source of truth: data.json → meta.publication and meta.exclusions.

What is deliberately not included
- 330 publication exclusions under PEP-FAIR-001: 218 class D protected concept (path or content marker) and 112 class B review-required. Default-deny; no release recorded.
- 13 build/backup/model/temp files that are not fair content (7 backup/temp, 1 model-artifact, 5 logs).
- 343 excluded paths on disk in total; 0 new files since the build.
No credentials are included.

Redaction
4 documents contained absolute local paths; each was replaced with [local path redacted] at build time. Full text is embedded only in the redacted form; data.json exports the build-wide count, not per-file status.

Verification
- verify_build.py: PASS (manifest matches sources; archive matches data.json; index carries the archive; machine layer matches data.json and contains no excluded path)
- security_check.py: PASS (pre-build and post-build; 345 documents)
- publish_machine.py --check: PASS (no excluded path; artifacts match data.json)
- Build anchored: 2026-12-23T06:40:46+00:00 (recorded after this deliberate rebuild); --check-anchor reports the current build matches the anchored build exactly.
- Drift vs the preceding 343-file anchor: changed=1, added=3, removed=0 (P084 README/results/limitations plus the Booth 19 README; the P084 prototype.py and floor-map.jsonl are excluded by PEP-FAIR-001).

Machine-readable layer
- site-index.json — stable-ID catalog of 24 booths, 346 files, 81 prototype registry rows, 66 findings, and 1 cleared publication (schema niph-fair/site-index/1.0).
- site-index.jsonld — schema.org graph; also embedded in the <head> of index.html.
- llms.txt — concise agent entry point.
- sitemap.xml is not written because no canonical deployment base URL is recorded.

Status
Local build only. Not published. Publication requires an active, unrevoked disclosure decision covering the publication itself, plus any Creator release for protected material.

  python build.py        (walk fair folder through PEP-FAIR-001; write data.json + archive.b64)
  python make.py         (regenerate machine layer, embed JSON-LD, write index.html; security gate pre/post)
  python verify_build.py --record-anchor / --check-anchor / --report VERIFY-REPORT.txt
