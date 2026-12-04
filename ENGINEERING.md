# Engineering evidence

Verification checkpoint 2026-11-04 in America/Chicago. Local commands are evidence of local checks only. A workflow file does not establish a remote CI result.

```sh
npm test
npm run test:coverage
```

The offline suite passes 143 tests in the current local run. All fifteen intended challenge paths are checked, with explicit assumptions for the parameterized quadratic derivation. All fourteen rule-book examples are executed by the same engine used by the application.

Regression evidence includes correct negative powers, rejection of negative-root squaring, conservative variable scaling, inherited domain conditions, an identically zero factor, missing divisor variables, cross-variable exact division, symbolic quadratic coefficients, invalid render targets, HTML escaping and resource limits. One seeded regression runs 400 exact linear cases. Diagnostic numeric probes are not used as affirmative proof.

From the sibling ysws_and_rewards_pipeline directory:

```sh
npm ci --ignore-scripts
npm run test:browser
```

These headless Chromium checks load the actual static application with no signed-in profile or external network. They complete and undo the first challenge, reject an invalid root step and huge exponent, run all seven quadratic derivation steps and inspect phone/desktop overflow.

Other browsers, arbitrary algebraic statements, general satisfiability of symbolic domains and human educational benefit are unverified. Inherited domain conditions are part of a result and cannot be discarded by an API caller. Passing tests are bounded engineering evidence, not a claim of mathematically complete or defect-free software.
