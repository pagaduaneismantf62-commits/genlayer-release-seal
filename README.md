# ReleaseSeal

![logo](logo.svg)

Verify a software release claim against its public release page — a GenLayer Intelligent Contract. The contract fetches the
live public page(s) itself (`gl.nondet.web.get`), asks validators to judge
with an LLM (`gl.nondet.exec_prompt`), and only stores a **closed-label**
verdict: **SEALED / MISMATCH / UNRESOLVED**. Leader and validators each re-fetch and
re-judge; consensus requires the exact same label
(`gl.vm.run_nondet_unsafe` custom validator). Fetched page text is fenced
as untrusted data in the prompt (prompt-injection defence); storage writes
happen only after consensus.

## Contract

- Source: `contracts/release_seal.py` (pinned runner header, no `latest`/`test`)
- Network: GenLayer Studio Next / Studio-dev, chain ID **61997**, RPC `https://studio-dev.genlayer.com/api` (alias `https://studio-next.genlayer.com/api`), test GEN only
- Contract address: `0xA1071418a5cd072F8B242AF6FB556b9cE12d0BE6` (fill after deployment; see deployment log in the BP summary)
- Write: `seal_release(record_id, release_url, claimed_version, claimed_digest_prefix) -> str` (the verdict label; `record_id` must be unique)
- Views: `get_record(record_id) -> str` (JSON), `get_count() -> u256`, `list_ids() -> str` (JSON array)

## Use it

1. Deploy in GenLayer Studio (paste the contract, Deploy) or with genlayer-js `deployContract` on `studioDevnet`, funding the wallet with free test GEN from the Studio faucet (`sim_fundAccount`).
2. Call the write method, e.g. `seal_release("demo-1", "https://github.com/genlayerlabs/genlayer-cli/releases", "v0.40.5", "")`.
3. Wait for the transaction to be ACCEPTED/FINALIZED and check `txExecutionResult` is success — finalization alone does not prove execution succeeded.
4. Read back with `get_record("demo-1")`.

## Expected verification result

SEALED if the page shows that version (digest check skipped when prefix empty); MISMATCH if it shows a different latest version; UNRESOLVED if the page cannot be fetched or is ambiguous. Validators re-fetch and must agree on the exact label.

## Trust model & limits

No oracle and no trusted relayer: validators fetch the same public source
and must converge on one label. The verdict is only as good as the source
page; a page that changes later does not rewrite the stored record, which
is the point — it is a timestamped receipt of what the source showed.
