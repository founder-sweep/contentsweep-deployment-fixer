# Find FastAPI deployment blockers before granting AWS access

Compare blocked and supported static assessments. Show stateful input outside the hosted envelope; no builds or AWS actions occur.

Owned synthetic example. Recorded results are clearly separated from live execution. Installing a skill does not install its runtime or authorize spending or uploads.

## Inspect the evidence

Read `manifest.json`, `expected.json`, and the fixtures before running. The walkthrough covers blocked, supported, stateful-unsupported. Results come from actual product MCP calls, not simulated responses. The free public page and downloads require no sign-in.

## Reproduce with your agent

Read the existing `review-fastapi-deployment` skill and its companion setup/tool references. Then follow `AGENT_PROMPT.md`. Create a dedicated Python 3.12+ environment and install `mcp>=2.3,<3`. Configure CONTENTSWEEP_DEPLOYMENT_FIXER_API_KEY privately in your environment; never paste its value into prompts, command arguments, URLs or source control.

These commands are qualified on macOS and Linux. Follow [client setup](https://github.com/SameagolStudios/contentsweep-deployment-fixer/blob/main/CLIENTS.md) for runtime installation. Use that environment’s Python to run the demo.

For deterministic verification from this repository root:

```sh
python demo/run.py --mode hosted --max-units 2 --output demo-results
```

The hosted allowance explicitly authorizes at most 2 evaluations of these named synthetic cases. Review the supplied field decisions before approving them. It grants no permission for customer files, purchases, destination writes, source edits or cloud actions. Hosted keys are your own; local analysis needs no hosted key.

Reuse the same output directory and allowance after an uncertain response. `resume.private.json` preserves quote/key/job identities before dispatch. Keep it private. Never start a new run merely because polling timed out. Changed customer data needs its own review and authorization. A completed rejection, block or warning can be billable as documented for this product.

## Interpret the result

Inspect `result.json` for assertions, complete reports and actual tool discovery. Expected stop cases are part of a passing demo. A deterministic runner is not a native agent completion. Machine-generated IDs, timestamps and local paths may differ; business values, coverage and accounting must agree.

Read-only bounded static FastAPI assessment. No imports, builds, cloud credentials, AWS execution, automatic fixes, runtime readiness assurance or infrastructure cost quote.

## Price and next step

Five trials per verified organization; $20/10 hosted plans. Free local tools. Supported completed assessments count even when blocked; unsupported/incomplete/platform failures do not.

[Read the full walkthrough and setup](https://mcp.contentsweep.ai/deployment-fixer/demos/fastapi-assessment) · [Product and current terms](https://mcp.contentsweep.ai/deployment-fixer)

Keep local/free options separate from optional hosted purchases. This example performs no purchase. Reports are bounded evidence, not runtime certification or proof of customer outcomes.

## Free local alternative

Verify version 1.0.0 against SHA256 `702e96cfa7c3a2daa5fb4cbee4feecf776653026e7c5739cd107bf78a7b102ae` before installation. Then use:

```sh
python demo/run.py --mode local --command /ABSOLUTE/TO/ENV/bin/deployfixer-mcp --output local-demo-results
```

Local reports expose engine findings; hosted reports add support/accounting semantics. Compare substantive evidence and coverage, not wrapper fields.

## Preserve original bytes in a native agent session

Some clients reconstruct file contents or rewrite object keys. Use this reviewed helper through the agent’s native shell tool to upload the exact checksum-bound fixtures, then continue with the product’s native MCP review, approval, quote, evaluation, report and retry tools:

```sh
python demo/transfer.py --confirm-upload --output demo-uploads/uploads.private.json
```

It uploads only the bundled synthetic files and prints owned upload IDs. It performs no approval, evaluation, purchase or destination write. Keep its identity file private and reuse it after an interruption. This mixed file-transfer/MCP workflow is disclosed in the native evidence.

<!-- demo-specific-walkthrough -->
## Interpret support and prerequisites

The blocked fixture links development `--reload` and a root user to Dockerfile evidence. The supported fixture permits a bounded static assessment, while ECS identity, network, IAM, registry and service prerequisites remain advisory until separately established. The [recorded free local result](https://mcp.contentsweep.ai/deployment-fixer/demos/fastapi-assessment/local-result.json) includes engine findings for the stateful fixture; hosted mode rejects that scope as unsupported without a debit. Local findings must not be presented as a hosted support decision. This demo performs no image build or AWS action.
