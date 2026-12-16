# Shardproof for Xcode

Review removed selectors in Xcode test plans before a build. After testing, catch missing and duplicate XCTest and Swift Testing functions across CI jobs, even when every job passes.

In a [SwiftUI cart example](https://github.com/bojieitsit/shardproof/tree/main/examples/ios-ui), two UI jobs both checked the empty cart. Both passed. The test that tapped **Add item** never ran. [Try the demo on Linux](https://github.com/bojieitsit/shardproof/blob/main/docs/github-actions-xcode.md#try-it-without-an-app) using recorded results from Xcode 27.3.

| What the jobs tested | Passes | Unique functions | Distribution |
| --- | ---: | ---: | --- |
| Empty cart and button tap | 2 | 2 | PASSED |
| Empty cart twice | 2 | 1 | MISMATCH |

## Compare test plans

When a pull request removes a test from the plan, even a complete run of the new plan can miss it. Compare the proposed `.xctestplan` with a trusted baseline in a separate step. Both files can be checked on Linux without building your app.

```yaml
- name: Review removed Xcode test selectors
  uses: bojieitsit/shardproof-action@v0.1.0-beta.2
  id: selection
  with:
    base-plan: base/Plans/Shop.xctestplan
    current-plan: proposed/Plans/Shop.xctestplan
```

See the [pull request workflow](https://github.com/bojieitsit/shardproof/blob/main/docs/github-actions-xcode.md#compare-test-plans) for both checkout steps. Supply version 1 plans with explicit `selectedTests` lists and matching targets and settings. A removed method selector triggers a warning. Adding methods alone passes. Changes to whole-suite selections or plans using `skippedTests` return `incomplete`.

This comparison checks the selections in the files. To verify which functions the jobs recorded, use a second step with the inputs below.

## Check your jobs

1. [Enumerate the complete plan](https://github.com/bojieitsit/shardproof/blob/main/docs/xcode.md#check-your-project) once with the same build and shared filters as the test jobs.
2. Keep your existing test splitter. Save one `.xcresult` bundle per job, or export each bundle to JSON on its Mac.
3. [Download the plan and all results](https://github.com/bojieitsit/shardproof/blob/main/docs/github-actions-xcode.md#pass-artifacts-between-jobs) into a final job. Add the verification step below.

Use Linux or macOS for JSON reports. Reading result bundles requires macOS and Xcode. The runner needs Bash and Python 3.9 or later. No pip install or app dependency is required.

```yaml
- name: Check Xcode test distribution
  uses: bojieitsit/shardproof-action@v0.1.0-beta.2
  id: distribution
  with:
    plan: plan.json
    shards: 2
    results: |
      first.json
      second.json
```

Set `shards` to the number of jobs you planned. List one literal result path per line in job order. Use the same configuration, OS, device model and architecture across jobs.

## Read the result

| Output status | Default | With `strict: true` |
| --- | --- | --- |
| `passed` | Success | Success |
| `mismatch` | Warning | Fails with code 1 |
| `incomplete` or `error` | Fails with code 2 | Fails with code 2 |

Use the job summary for counts or read the `status` and `exit-code` step outputs. To fail on removed method selectors or on missing, duplicate or unexpected functions, add `strict: true` under `with`.

Keep all original test jobs required. Failed and skipped functions count as recorded attempts. The check counts parameterized tests once per function. It cannot verify individual arguments or UI interactions.

## Privacy and support

The action reads the plan and test reports on the runner. It writes counts to the GitHub job summary and sends no reports to a Shardproof service. Test names and parameters can contain private information. Set `summary-only: false` only if it is safe to show test IDs in the job log. Restrict access to your artifacts.

This distribution packages the verifier from [Shardproof 0.1.0b6](https://github.com/bojieitsit/shardproof/tree/56a9721f72c52ac50ee3338827d925fb481ddc89). Development and support take place in the [main repository](https://github.com/bojieitsit/shardproof). [Report a problem](https://github.com/bojieitsit/shardproof/issues/new?template=bug_report.yml) with a small synthetic example and keep raw reports private.

[MIT license](https://github.com/bojieitsit/shardproof-action/blob/main/LICENSE)
