<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="aqta-profile-dark.png">
  <img src="aqta-profile-light.png" width="100%" alt="Aqta. Security for AI agents that act. Rón, the Seal mascot, sits beside the name.">
</picture>

Aqta builds Seal. For payments routed through Seal, the gateway checks the agent's request against what a person approved. It signs the decision either way, so a reviewer can check the record offline.

[aqta.ai/seal](https://aqta.ai/seal) · [Verify a record](https://app.aqta.ai/verify)

</div>

Try it yourself. Verify a sample payment decision, change `BLOCKED` to `ALLOWED`, then run the same check again.

```sh
curl -sO https://app.aqta.ai/samples/sample-action.json
npx aqta-verify-receipt --profile action-1 \
  --key 9Y3Eiq6V8QjRDUM5nPqSwKIOPQaoEU4SbagfYFdvWa4 sample-action.json
```

The first run prints `valid  BLOCKED`. After the edit it prints `invalid  signature check failed`. This sample is an ACTION-v1 record, so the command uses the `action-1` profile.

## What you can build with

- [**attestation-spec**](https://github.com/Aqta-ai/attestation-spec): verify a decision. The open record formats, with verifiers in Python and TypeScript. The draft post-quantum profile can verify an ML-DSA companion signature alongside Ed25519.
- [**paybound**](https://github.com/Aqta-ai/paybound): try an agent payment on BNB Chain testnet. The approved payment goes through once; a changed recipient is refused. [Try to break it](https://paybound.aqta.ai) · `npm install paybound`
- [**seal-log-witness**](https://github.com/Aqta-ai/seal-log-witness): lets anyone check that Seal's public log grew consistently between signed log heads. Aqta runs the witness, and Sigstore's public Rekor log timestamps each new head it records.

## Other Aqta projects

- [**bounds**](https://github.com/Aqta-ai/bounds): PDF redaction that runs entirely on your device.

<sub>Aqta Technologies Limited · Dublin · [hello@aqta.ai](mailto:hello@aqta.ai)</sub>
