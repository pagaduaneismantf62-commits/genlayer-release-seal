# ReleaseSeal

![logo](logo.svg)

Verify a software-release claim against its public release page — a GenLayer
Intelligent Contract that **extracts evidence and compares it in code**, rather
than storing an agreed model label.

How it works:

1. The contract fetches the release page/resource itself (`gl.nondet.web.get`).
2. It **extracts** the version/tag and asset digests actually shown —
   deterministic parsing first (`tag_name`, `sha256:` digests, asset
   name↔digest pairs), LLM extraction with a closed JSON schema only as
   fallback. Fetched text is fenced as untrusted data in the prompt.
3. **Contract code compares** extracted vs claimed: normalised version
   equality, and claimed digest (full or prefix) against every extracted
   digest/asset. The verdict — **MATCH / MISMATCH / UNRESOLVED** — is derived
   by that comparison, never asked of the model.
4. Leader and validators each re-fetch and re-extract; consensus
   (`gl.vm.run_nondet_unsafe`) requires the same extracted version and the
   same comparison outcome. The stored record contains the extracted
   evidence fields (`extracted_version`, `extracted_digests`,
   `extracted_assets`, `matched_asset`, `version_match`, `digest_match`),
   so anyone can audit *why* the verdict is what it is.

## Contract

- Source: `contracts/release_seal.py` (pinned runner header, no `latest`/`test`)
- Network: GenLayer Studio Next / Studio-dev, chain ID **61997**, RPC `https://studio-dev.genlayer.com/api`, test GEN only
- Contract address (v2): `0xa34aB61926b2f8a6b3a54a13DA99a4AE5ef0E589`
  - deploy tx `0xd37a1e93ee187a3ce1e4f6a364869463a28465e4ae0a556335810453c82d3a41`
- Write: `seal_release(record_id, release_url, claimed_version, claimed_digest) -> str`
  (verdict; `record_id` must be unique; `claimed_digest` may be a prefix or empty)
- Views: `get_record(record_id) -> str` (JSON incl. extracted evidence),
  `get_count() -> u256`, `list_ids() -> str`

## Demo (live on Studio Next, 2026-12-17)

Fresh record IDs against a real, fetchable release resource — GitHub CLI
v2.108.0 (`https://api.github.com/repos/cli/cli/releases/tags/v2.108.0`,
human page: https://github.com/cli/cli/releases/tag/v2.108.0):

1. `seal_release("seal-20261217-match", <url>, "v2.108.0",
   "4fd0bf8b248d6a2c9f8a2701af24241e577d0995c5bba6cdcc2e4cf81ed13cac")`
   → **MATCH**. Stored record: `extracted_version="v2.108.0"`,
   16 extracted digests, 8 extracted assets, `matched_asset=
   "gh_2.108.0_checksums.txt"`, `version_match=true`, `digest_match=true`,
   `extraction_method="deterministic"`.
   Write tx: `0x08435fde5ee1489c437b8eaa7fa4e37636c0c471d00f41090f08e32c3acfde9a`
2. Same page, claimed digest `deadbeef…` (absent from the release)
   → **MISMATCH** (`version_match=true`, `digest_match=false`), proving the
   digest is actually checked against extracted evidence.
   Record `seal-20261217-mismatch`, write tx `0xf22b03595ec257e0ef9bfc95d0a485a703693b12e551c776bca68beb70e209d0`.

Read back with `get_record("seal-20261217-match")`.

## Use it

1. Deploy in GenLayer Studio or with genlayer-js `deployContract` on
   `studioDevnet`, funding the wallet with free test GEN (`sim_fundAccount`).
2. Call `seal_release` with a fresh `record_id`, a fetchable release
   page/resource URL, the claimed version and claimed asset digest.
3. Wait for FINALIZED and check `txExecutionResult` success.
4. Read `get_record(record_id)` and inspect extracted vs claimed fields.

## Expected verification result

MATCH only when the extracted version equals the claimed version and (when a
digest is claimed) an extracted asset digest matches it; MISMATCH when the
page shows a different version or shows digests but not the claimed one;
UNRESOLVED when the page carries no usable version/digest evidence.

## Trust model & limits

No oracle, no trusted relayer: validators fetch the same public source and
must converge on the same extracted evidence and comparison. The verdict is
only as good as the source page; a page that changes later does not rewrite
the stored record — it is a timestamped receipt of what the source showed.
