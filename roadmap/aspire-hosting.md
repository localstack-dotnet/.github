# Aspire Hosting roadmap

Updated 2026-12-21 for the 17.0 delivery and acceptance review. The original composition design dates to 2026-11-28.

This file owns Aspire Hosting's status, backlog and open decisions. The [organization roadmap](../ROADMAP.md) owns cross-product priorities. Current behavior, configuration and rules live in the [Aspire Hosting repository](https://github.com/localstack-dotnet/dotnet-aspire-for-localstack). Hard-to-reverse decisions live in its ADRs, and the words used here follow its glossary (landed in [#56][pr56]: [ADRs][adr], [glossary][glossary]). Dated research, plans and experiments are in the organization's private archive and are cited here by date and title.

Evidence for this re-plan (internal evidence, 2026-11-28):
- "Aspire Hosting 17.0 composition design" (owner-approved 2026-11-28, sections 5, 7, 8, 8a and 10 hold the decisions);
- "Aspire Hosting 17.0 release plan" (workstreams W1 to W9 and the Azure track; the composition design supersedes it where they differ);
- "Aspire 17 experiments" (X1 through X21, including X14b),
- "Architecture review", "Aspire 17 opportunity map", "AWS delta" and "Floci AWS parity and packaging";
- "Floci visibility plan for the LocalStack .NET family" (marketing and search; owner decisions pending).

## How to use this document

This is the backlog and the agreed direction, not an implementation plan. In progress includes local work. Only changes on `release/17.0` count as integrated. **Done does not mean published.** Release history belongs in the [changelog][changelog-17]. Package, framework and image values belong to the repository's manifests; this file does not copy them.

🔜 Not started · 🔬 Design or evidence still needed · 🔨 In progress · ✅ Done on `release/17.0`

## Status

| ID | Workstream | Status | Next step |
| --- | --- | --- | --- |
| W1 | Foundation | 🔨 | Analyzer policy and CodeQL remain |
| W2 | Core shape (breaking) | 🔨 | Merged with W3 and RR in [#58](https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/58) (`0a7a816`). The trusted runtime pair and the packed-consumer check passed on the final revision. Typed readiness merged in [#64](https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/64) (`bb8251f`): `AwsEmulatorService` replaces the provisional `LocalStackServices` catalog, which removes that release blocker. Remaining: activation, migration guide and publish-mode items below |
| W3 | LocalStack.Client decoupling and connection styles | ✅ | Merged in [#58](https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/58). Packed consumer and runtime verified on the final revision |
| RR | Route by reach and the identity sentinel | ✅ | Merged in [#58](https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/58). Runtime evidence from the trusted pair on the final revision. [#65](https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/65) (`de44148`) narrowed container auto-wiring to actual AWS stack consumers: a bare `WaitFor(stack)` no longer wires a prebuilt container, and reference targets are matched through guarded accessors that fail closed |
| W4 | Dashboard, commands and inventory | 🔬 | Command set narrowed by X1, X2, X3, X6 and X7; builder picks the final set |
| W5 | TypeScript and Go AppHosts using the same .NET implementation | 🔨 | ATS export surface and TypeScript and Go export contract check merged in [#61](https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/61). Floci AWS exports merged in [#62](https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/62), following the #61 pattern. Next: verify every feature |
| W6 | Startup initialization (#26) | 🔨 | Merged in [#60](https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/60) for LocalStack: native script mounts, ready-stage health gating and a one-shot seeder. The current licensed runtime passed. Floci AWS verification is next, now that Floci AWS is merged |
| W7 | Acceptance and runtime | 🔨 | [#65](https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/65) (`de44148`) added the allowed-composition scenarios in both declaration orders, an exact runtime manifest (every observed test identity is listed, no silent exclusions) and a live SQS round trip from the packed package against the legacy LocalStack profile. Open: the composition matrix on the other backends, the CDK asset scenario and the stable gate |
| AZ | Azure preview ([#18][i18]) | 🔨 | Tasks 1–2 merged in [#63](https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/63): Floci Azure workload identity, caller-scoped CA trust, the sentinel, and address selection for AZ-9 and AZ-10. Task 3 merged in [#66](https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/66) (`4121eaa`): the live measurement on both emulators selected stock provisioner reuse (one guarded non-public seam), with the ARM target guard, in-memory deployment state, a synthetic credential, the Bicep compiler preflight, role-assignment adoption, ARM output translation and adopted health isolation. Next: Task 4. LocalStack Azure 2026.12.0 has no data-plane MSI route; workload authentication there waits for an owner decision (see Open decisions) |
| FL | Floci backends for AWS and Azure | 🔨 | Floci Azure merged in [#63](https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/63). Floci AWS Tasks 1–3 merged in [#62](https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/62) (`4b01d46`): the backend, the CDK endpoint redirect, the scrubbed npm and Node environment, and the ATS exports. Its trusted runtime pair passed. Task 4 merged in [#64](https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/64) (`bb8251f`): typed services from Ledger v1.1.0 and explicit readiness on both AWS backends. Next: Tasks 5–6. Waiting for owner ratification: LocalStack `WithDataVolume` was dropped, because the Q21 diagnosis found truncated S3 reads after a container replacement (see Upstream Watch) |
| W8 | Discoverability | 🔬 | Confirm outreach and package metadata timing |
| W9 | Upstream | 🔬 | Drafts only; filing needs owner approval |

## Release direction

- **17.0 is a full release.** Breaking changes are allowed. The 13.x line gets no servicing. Deprecated APIs are removed (done in W1). Every workstream below is in scope; nothing in this file is a "later" candidate unless it says so.
- **Branches.** Each workstream lands as a pull request into `release/17.0` with a line-by-line review and its documentation in the same change. `master` stays on 13.6.0 until the owner merges the draft [#54][pr54].
- **Previews.** Each push to `release/17.0` publishes `17.0.0-preview.N` to GitHub Packages. The same revision must first pass the build, the trusted current and legacy runtime pair, and the packed-consumer check.
- **Release targets.** `LocalStack.Aspire.Hosting` 17.0.0 stable for AWS does not wait for Azure. `LocalStack.Aspire.Hosting.Azure` preview requires both Azure backends and the W7 mixed-cloud scenario. Run the two workstreams in parallel.
- **Composition rules** are the accepted ADRs: an enabled cloud emulator routes its cloud ([0001][adr1]); one package per cloud ([0002][adr2]); one enabled cloud emulator per cloud and no real-cloud hybrid ([0003][adr3]); adoption of typed Azure resources ([0004][adr4]); one AWS connection style per auto-wired application workload, independent of Azure references ([0005][adr5]); route by reach and inspect every workload ([0006][adr6]); emulators are endpoint resources ([0007][adr7]). This roadmap tracks their implementation.
- **Working principle:** no workaround and no shortcut; best practice, pragmatically. A workaround needs the four conditions in the repository's [deviation rules][deviations]: proven seam absence at the pinned source, an upstream issue or PR (W9), a contract test, and a removal condition in Upstream Watch.
- **Order.** Combine W2, W3 and RR first, from `release/17.0` with one writer; the TypeScript and Go export check closes that step, before the Floci and Azure entry signatures freeze. Advance Azure verification alongside: the offline provisioner measurement in parallel, then one container-heavy Azure lane. Use both to identify genuinely shared mechanisms. W4, W5 and W6 build on the resource model; each gets its detailed plan when it is next. W7 runs throughout. W8 and W9 track discovery and upstream work.
- **Release criteria** (owner decision, 2026-12-19). AWS stable: the W7 stable gate, a real request against the packed package and automatic CDK FILE/ZIP publication on both AWS backends. Azure preview: both Azure backends, the minimum operations per backend and the W7 mixed-cloud matrix.
- **Owner approval (since 2026-12-20):** stable publication, anything on `master`, posts outside the organization (upstream issues and PRs, aspire.dev), GitHub settings, secrets and publication trust, and product decisions the spec does not cover. Pushes, pull requests, CI runs, issue comments and closes in this organization, and merges into `release/17.0` after green CI and an independent review need none ([approval rules](https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/AGENTS.md#autonomy-and-approval)).

## Cross-repository dependency

- **A LocalStack.Client contract test for the identical-value case is a prerequisite of Hosting 17.0.** On the LocalStack.Client connection style, Hosting 17.0 also sets the standard AWS endpoint and region settings to the same emulator and region as the `LocalStack__*` settings, so plain AWS SDK code in a .NET project reaches the emulator instead of the real cloud ([ADR 0005][adr5]). The published Client 3.0.0 already routes and signs correctly in that case: 12 of 12 passed across LocalStack 4.14.0, the authenticated current runtime and Floci 2.5.0, on both Client factories (measured 2026-11-28). Client now has [shared contract scenarios](https://github.com/localstack-dotnet/localstack-dotnet-client/tree/release/3.1/tests/LocalStack.Client.Functional.Tests/Scenarios/IdenticalDualConfiguration). No new Client release is needed for Hosting 17.0.
- **Not gating Hosting 17.0:** [localstack-dotnet-client#27][client27] (precedence when the `LocalStack__*` and standard AWS values conflict) and [localstack-dotnet-client#50][client50] (presigned S3 URLs point at real AWS in proxy mode) are Client workstream items. Hosting's own settings never produce conflicting values.
- **Client Trusted Publishing policy** (carried from the 13.6.0 release review, agreed 2026-11-15): the Client's NuGet policy has scope All and glob `*`, so a token from its workflow can push, unlist or stage every LocalStack .NET package, this one included. Narrow it to push-only and the Client's own package IDs. Open.
- Other open Client work, including the follow-ups from [localstack-dotnet-client#83][client83], is kept in the [organization roadmap](../ROADMAP.md#client-3x-candidates).

## Workstreams

### W1 — Foundation

Done on `release/17.0`:
- Aspire 17.0.0 and Aspire.Hosting.AWS 13.7.4; playgrounds and tests on `AddDotnetProject` and the SDK AppHost (the Lambda `ProjectResource` exception stays).
- The twelve deprecated LocalStack.Client-shaped members removed, with migration notes in the changelog; the 13.x "no servicing" statement.
- .NET 11 SDK, C# 15 and `net10.0;net11.0` targets ([#52][pr52]). This closes the old .NET 8/9 end-of-support decision.
- Positional `null` calls to `AddLocalStack` compile again (the old CS0121 item). W2 replaces the overload set with one entry method, which removes the ambiguity for good.
- Versioned, trusted preview builds and gated publication on integration pushes ([#50][pr50], [#51][pr51]).
- Tooling standardization ([#55][pr55]): target frameworks read from MSBuild instead of copied; a tool manifest for the Aspire CLI and Slopwatch; one composite action for runner setup; the CDK CLI pinned with a template gate; preview versions from the project's evaluated version; `master` and `release/**` as the only push and PR base patterns; DCP session-directory ownership respected in test cleanup.
- Engineering standards ([#53][pr53]): coding style, testing style, quality gates, slop review, workflow; Slopwatch is a mandatory gate.

Remaining:
- **Package identity.** The AWS project owns its package ID. Verify that build and consumer checks read the evaluated value for each package.
- **Analyzer arbitration review** (old WS0.5). Derive a policy for this repository's analyzers: shipped defaults, overrides with reasons and removal triggers, scoped test exceptions. The analyzers are already installed; this is a policy review, not a missing-package task.
- **CodeQL quality.** A July run reported low call-target coverage under `build-mode: none`. Re-check before proposing a change.
- [#56][pr56] landed the ADRs and glossary. Check references to the old workstream IDs against the mapping below.
- Routine dependency maintenance continues under the repository's dependency rules.

### W2 — Core shape (breaking)

- **Entry method.** `Add…` declares the emulator and its presence is the routing decision; `UseLocalStack` is removed ([ADR 0001][adr1]). One entry method per backend, with one `Action<TOptions>` and no overloads, exported to the polyglot type system with a DTO options record. The method never returns null; the disabled state is `IsEnabled` on the resource.
- **Enable switch.** One configuration key per emulator kind. A disabled handle contributes no container, settings, waits or reference signal. Never retarget it to another vendor. Test switching by configuration with both handles declared and only one enabled. Without an enabled emulator the ordinary configuration applies to that cloud. Local AWS with real Azure and the reverse are allowed; verify with recording controls. The legacy host `LocalStack:*` section, `UseSsl` and `UseLegacyPorts` are removed. An explicit region beats `IAWSSDKConfig`; a session token becomes optional.
- **Concrete return types.** `IResourceBuilder<LocalStackResource>` and the matching types for the other backends; `ILocalStackResource` is deleted. Emulator resources stop implementing `IResourceWithConnectionString` and expose endpoints; `WithReference(emulator)` stays as the container routing signal and dashboard edge (#12, [ADR 0007][adr7]). The builder records how polyglot AppHosts read the URL and region without a connection string.
- **Container options.** The `LocalStackContainerOptions` mirror properties are removed in favour of Aspire's own APIs: lifetime, volumes, bind mounts, image, pull policy, environment. This closes the old container-options immutability question and the container-capability exposure question.
- **Typed readiness** (done in [#64](https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/64)). Generate the full `AwsEmulatorService` enum from the [shared catalog](../ROADMAP.md#shared-aws-service-catalog) (Ledger `v1.1.0`) for `WithEagerServices`. The provisional `LocalStackServices` string catalog is removed; 17.0 ships no public string fallback for service names. Reject an explicit requirement before startup when the backend has no mapping or cannot report the service. Ordinary SDK use remains available. Keep vendor options such as activation on their own backend.
- **Activation.** For the qualified current image, recognize the exact Docker Hub alias `index.docker.io`. Preserve custom registries and legacy behavior. A missing required token leaves the emulator in `FailedToStart` with a diagnostic and no container. Never log the token.
- **Registration.** Each entry method calls an idempotent bridge registration that subscribes once to the builder-phase `BeforeStartEvent`. Call order in the AppHost stops mattering (X17).
- **Composition guard** runs first in that subscription and rejects forbidden combinations before DCP starts ([ADR 0003][adr3]): two emulators for one cloud (including another package's emulator resource for that cloud), an AWS emulator with DynamoDB Local, and a resource bound to the other cloud's emulator.
- **Deferred wiring** registered once at construction time, so dashboard restarts do not duplicate it. Callback precedence is set deliberately (old WS6 environment-callback timing).
- **Endpoint views.** Resolve injected endpoints from each consumer’s network. Each backend owns the URLs it advertises in responses. Test both network views separately.
- **CDK bootstrap** inserted before the first AWS resource and named per emulator, tested in both registration orders (X17). Replaces the Remove/Insert ordering.
- **`DOCKER_HOST`** only with the Docker socket (#35).
- **Reflection on AWS internal types** stays under the workaround conditions: a typed internal-type table, `ConstantsTests` as its contract test, removal through W9.
- **Publish mode.** Emulator resources are excluded from publish output; adoption, the guard and wiring run in run mode only. A published AppHost describes the real clouds.
- **Migration is a release gate.** 17.0 intentionally breaks the 13.x AppHost API. Warn once and ignore the legacy AppHost section. Each breaking PR adds its before/after example to the upgrade guide. Compile examples against their respective versions. Cover key mappings, defaults, the Client dependency, CloudFormation, CDK, Lambda, Floci and a checklist. Link from the changelog's `Removed` section and release notes. No compatibility shims, analyzer or code fix.

### W3 — LocalStack.Client decoupling and connection styles

- **Remove the `LocalStack.Client` package reference** ([ADR 0005][adr5]). Hosting owns the supported `LocalStack__*` keys and drops the legacy-port key. Apps that use the Client keep working without the hosting package pulling it in. This closes the old parked item about exposing Client session helpers.
- **Native CloudFormation client** (`ServiceURL` plus `AuthenticationRegion`). X4 showed the AWS provisioner replaces snapshot URLs and its console-link guard reacts to the Client proxy's AWS-shaped endpoint. The native client removes the real-AWS console links, which was the owner-reported navigation defect.
- **One AWS connection style per application workload.** LocalStack.Client style (`LocalStack__*`, plus the standard AWS endpoint and region settings with identical values) or AWS SDK style (`AWS_ENDPOINT_URL` in the workload's network view, region, credentials, and `LocalStack__UseLocalStack=false`), or contained. Defaults: .NET projects get the LocalStack.Client style on every AWS backend; other application workloads get the AWS SDK style. `WithAwsConnectionStyle` takes precedence over the emulator default. `Contained` supplies a local identity without injecting an endpoint. Azure references remain independent.
- **One code path per resource kind:** CloudFormation template, CDK stack, imported stack, SQS event source, DynamoDB Streams event source, workload reference, and later kinds such as the run-mode `-local` CDK stack from `aws/integrations-on-dotnet-aspire-for-aws` PR #246. Test individual outputs and CDK construct references separately from whole-stack references (O02, O03).
- Reject a conflicting global `AWS_ENDPOINT_URL` in the AWS SDK style. Accept the equivalent emulator endpoint for that workload. Report the resource and key without the value.
- **DynamoDB Streams account endpoints** on the LocalStack.Client style: X9 passed for routing and signing on both runtimes; keep `AWS_ACCOUNT_ID_ENDPOINT_MODE=disabled` as the fallback if a later SDK changes that.
- **Docs** for the AWS SDK style: the `AWSSDK.Core` floor, S3 path-style, profile shadowing, and proxy-routed API calls versus browser-facing or presigned URLs (old inbox item; Client #50).
- Both styles are tested on both AWS backends for .NET, container and JavaScript workloads, each with a competing ambient identity.

### RR — Route by reach and the identity sentinel

[ADR 0006][adr6]. In run mode, start with the builder's `BeforeStartEvent` sweep. Reconcile new workloads in the dependency-injected handler and just before orchestration. Attach settings and checks only once. Reject concurrent hosted-service startup when an AWS emulator is enabled. In each pass:
1. AWS local tools by type: the Lambda emulator and the API Gateway emulator get credential settings and no `AWS_ENDPOINT_URL*`, because their bundled SDK mis-signs custom-endpoint requests. The two event-source pollers keep their connection styles.
2. Every host process (project, executable, language app resource) gets its connection style without a reference. No `WaitFor` and no graph edge are added.
3. Auto-wire Dockerfile builds as application code. For a prebuilt container require an explicit style or a reference to the enabled emulator, SDK configuration or an AWS resource. Include model-attributable outputs and constructs. Distinguish a wait-only container from another consumer of the same stack. Do not parse values. `WithReference(emulator)` adds one readiness wait and dashboard relationship for an enabled handle ([ADR 0007][adr7]).
4. Inspect every workload. Reject an unsignalled container's `.aws` mount before orchestration. Register the read-only identity sentinel last for environment checks. An unconfigured container with visible credentials or a profile, or a workload with a visible real AWS endpoint, fails its own start. The connection-style writer rejects conflicting credentials separately.

Mask inherited AWS profiles with empty `AWS_PROFILE` and `AWS__Profile` on host processes, including pollers. Remove model keys on containers. Test mixed-case inheritance on Windows. Set the region and `AWS_EC2_METADATA_DISABLED=true`. Exercise competing identities on both vendors. Document early environment evaluation, deferred values and callbacks added after inspection; this is not network enforcement.

### W4 — Dashboard, commands and inventory

The old "LocalStack HQ" vision, made concrete for 17.0: resources running inside the emulator become visible in the dashboard, the CLI and agent tools.

- **Identity:** a type label with the backend and image tag, an icon, and a backend panel (edition, version, activation, connection style, URLs per network, requested versus running services). This carries O11.
- **Commands:** apply the [caller permissions in ADR 0008][adr8]. Verify operations per backend before exposing them. Cover AWS queue, object, table, function, messaging and stack operations, plus Azure Blob, Queue and Table operations. Evidence so far:
  - health and info: `/_localstack/info` returned the same nine keys on both runtimes (X2);
  - SQS peek works without consuming messages, but `MaxNumberOfMessages` does not bound the result (X2), so the command must bound it itself;
  - restart one service: **dropped** unless a scoped route is found; the tested route reset every service (X2);
  - CloudFormation stack events and resources, SQS purge and send, Lambda invoke with JSON and a log tail, file upload, EventBridge put, SNS publish, and a UI-only diagnostics bundle: not yet tested.
- **Inventory coverage on both clouds:** include every type discoverable through general listing, regardless of dedicated command coverage. Use direct service queries on the same emulator for priority gaps. Verify a resource without dedicated commands and distinguish empty, unavailable and failed listings. In X1, Cloud Control returned 501 on legacy even with a queue present; verify that SQS can list it directly.
- **One child per service on both clouds:** show discovered resources in its details, including those created by a running application. X7 demonstrated changing snapshot visibility. Refresh automatically by default and on demand. Bound concurrency, check for unintended service starts and keep inventory failures independent of health.
- **Links:** verify the exact Floci UI or LocalStack Resource Browser instance and explain login and license requirements. Anonymous LocalStack links led to sign-in (X3). Never point local resources at real cloud consoles.
- **Agents:** use Aspire commands, hide helpers and verify access at invocation. No separate MCP server.
- **Optional shell:** qualify an isolated local AWS shell and evaluate the Azure equivalent where supported. No custom terminal or CLI wrapper. A Mermaid resource graph in the docs remains optional.

### W5 — Any-language AppHost

- **First-class TypeScript and Go** ([ADR 0002][adr2]). Target every Hosting feature Aspire can expose on all four backends. Keep the TypeScript stable and Go preview labels separate from feature coverage. Verify each capability through generated SDKs against the same .NET behavior. X5 and X18 are partial evidence; X18 checked disabled handles, not full parity.
- ATS export with one DTO per entry method, and `IResourceWithCustomWithReference` so the core `withReference` works.
- **CloudFormation template access (D2).** `Aspire.Hosting.AWS` 13.7.4 has a .NET template method but does not export it. Recheck the delivery version before considering any shared .NET forwarding export. Use the official provisioning path. No hand-written TypeScript or Go implementation, second template engine or automatic expansion to Azure template APIs.
- `EnableAspireIntegrationAnalyzers`, and a CI contract test on `aspire sdk export --language typescript|go`. It lands at the end of the W2/W3 combination so the Floci and Azure entry signatures follow its accepted forms. X5 found that `aspire sdk export --package` needs `PackageName@Version`, not a project path.
- Generated-language acceptance: export, load, type-check, start, and enabled, disabled and reference journeys, plus existing C# consumers.

### W6 — Startup initialization

[#26][i26] reports a failed CloudFormation email identity, a working SES v1 callback and no public way to mount scripts at the time. It does not establish that the v1 call needs Pro. The callback reads `resource.Options` and a connection string; neither is the 17.0 contract.

**No seed API or seed resource in 17.0** (owner decision, 2026-12-19). #26 closes with a tested native example.
- Verify `WithBindMount` and `WithContainerFiles` on the concrete emulator builder. Check whether emulator health waits for the ready stage. Where a backend reports required initialization hooks, distinguish successful scripts from a completed stage containing a failure.
- For application-owned setup, test an ordinary one-shot workload that receives local settings by reach, with Aspire's `WaitForCompletion` on its dependents. When emulation is disabled, a seeder runs against the ordinary configuration: document guarding its declaration with `IsEnabled` and test that the guarded seeder is absent.
- Check what an AppHost callback like the one in #26 can read from public API. Report a missing capability with a caller example; do not add API for it in W6.

### W7 — Acceptance and runtime

- **Azure preview gate and flagship playground.** In one AppHost the same application reads a unique SQS message from a CloudFormation queue and writes its bytes to a typed Azure Blob resource. Independently read the object and verify queue and storage identities. Exercise LocalStack AWS and Floci AWS with each Azure backend, from host and container workloads on both supported frameworks; the LocalStack AWS pairs also run on the legacy and current profiles. That is 24 runs, at the release gate and nightly, with the current profile only on the trusted route. Swap one backend while retaining workload logic and typed declarations. A single-cloud application must not depend on an unrelated resource's readiness. Verify disabled declarations and publish output separately.
- **Composition matrix** (composition design, section 8): every allowed combination gets an end-to-end AppHost scenario that checks routing, identity and isolation at the real callers; every forbidden combination is rejected before start, with a recording boundary proving no provisioning attempt and no cloud call. Every scenario runs on `net10.0` and `net11.0`. LocalStack current and legacy are runtime profiles of one backend; Floci gets its own column.
- **AWS stable gate:** require Floci AWS integration tests on the secret-free PR route alongside legacy LocalStack. The stable candidate must also pass the trusted current LocalStack profile. Require all three profiles on the same revision and both targets; compare shared cases by identity, not totals. Implement this gate without exposing activation credentials to untrusted jobs.
- **Packed-package runtime scenario** (open since 13.6.0; done for the legacy LocalStack profile in [#65](https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/65)): the packed-consumer check now creates, sends and receives an SQS message through the packed `.nupkg` for the same SHA against the running legacy emulator. The trusted pair still runs the source projects.
- **Runtime session limit:** the trusted pair's sequential current-profile suite outgrew the 20-minute session limit once typed readiness added tests. Since [#64](https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/64) the limit is 45 minutes, with a 60-minute step limit that leaves room for the build. If the suite approaches 45 minutes, find out why it is slow before raising the limit again.
- **CDK asset scenario on both AWS backends:** FILE and ZIP byte readback, second-run reuse, `ExpectedBucketOwner` (O07). X10 found no Floci gap: the upload worked when the manifest was passed to the uploader directly. In the scratch fixture, AWS hosting 13.7.4's provisioner selected no asset manifest, which is backend-independent. If the scenario fails on both backends, root-cause it as an AWS hosting or package defect and draft the upstream issue (W9). Floci claims CDK assets only after the scenario passes on Floci.
- **Current default refresh:** qualify the latest exact version tag before changing the default. X1's November inventory control was not release qualification. Include a failed-update rollback case.
- Keep the last token-free LocalStack image as the frozen legacy profile. Each repository owns its version tags and tests independently.
- Command and inventory tests (W4) on current and legacy; polyglot tests (W5).
- **Carried from WS5:** regressions for bare explicit references, #24 and #34 stay and move to 17.0 APIs; callback coverage for `LOCALSTACK_HOST`, ordering and global hooks; assertion strength (exact env values, real outcomes) and fixture isolation (region assumptions, shared data, global-hook cleanup); bootstrap, error, cancellation and asset-security acceptance; consumer-test guidance (allocated endpoints, readiness, persistent lifetime, parallel AppHosts, packed and CPM consumers).
- **Still tracked, cause unknown:** the October redirect timeout (do not raise timeouts or add retries; a recurrence needs gateway logs from a scrubbed artifact sink); native Windows and macOS external cancellation; the old SQS failure note (unverified; needs a failing run before any classification or skip); the hosted Windows runner losing communication during Run Unit Tests (2 of about 22 Windows runs by 2026-12-21, both push or dispatch runs; the runner died, no test hung). Diagnose it with runner resource evidence; do not add retries or serialize tests.
- **Runtime platform risks** carried from WS7: new providers, CloudFormation update and removal, old-state incompatibility, removed in-image tools, URL, DNS, TLS and signing, license cache and offline use, child runtime images. Native Lambda debugging, layers and persistence are feature-specific entitlement checks, not package editions.
- **Deployment-artifact drift checks** (O10): candidate. X8 showed Aspire's output comparer works when artifacts are placed explicitly under its root; no new comparison engine is needed. Not selected.

### AZ — Azure package

[Issue #18][i18] targets local provisioning and use of typed Azure resources from the same AppHost. Qualify LocalStack and Floci independently ([ADR 0002][adr2]).
- **Provisioner reuse** ([ADR 0004][adr4]): measure whether Aspire's own deployment path can target the selected emulator through a public extension or a narrow, tested adapter, against the adoption path (exclude eligible resources from native provisioning, deploy their generated templates locally and complete the current provisioning task after validating outputs). Verify identity, health, output mapping and fresh deployment on restart, not just ARM connectivity. Preserve existing per-service emulators. Selection (owner decision, 2026-12-19): of the paths that meet every requirement, the one that re-implements less upstream behavior wins; every non-public seam has a contract test. Either path checks the resolved ARM target before provisioning and stops the AppHost if it is not the selected emulator, and keeps local deployment state in memory without touching the developer's real Azure state. Two offline measurements on 2026-12-19 deployed through stock Aspire 17.0.0 with one internal ARM seam and three public seams (credential, deployment state and a run-ending observer). A rejected deployment ended the run with a non-zero exit, also after an earlier resource succeeded. Stopping during a deployment ended the host but did not cancel the stock deployment. On 2026-12-20 the owner accepted that, Aspire's own provisioning log and an earlier resource's published outputs ([ADR 0004][adr4]). The live ARM measurement on each emulator decides the path. Choose one path before implementation.
- **Service-agnostic:** no per-service list or allowlist. A rejected deployment ends the AppHost run with a non-zero exit code and the sanitized cause, resource and backend. Aspire provisions after `StartAsync` returns, so that call cannot carry the failure (owner decision, 2026-12-19). Stopping the AppHost during a local deployment ends without an indefinite wait; it does not cancel the deployment in the emulator. Outputs an earlier resource already published stay published, and the run still fails. The package depends on `Aspire.Hosting.Azure` rather than each typed service package. For preview, each backend must demonstrate Storage (Blob, Queue, Table) and at least one non-Storage service with a different output shape. That service may differ by backend. Link each claim to its test.
- **One application and one infrastructure definition:** keep the standard Azure client registrations and typed declarations. Test without a real Azure account, subscription, Azure CLI or login. For Bicep deployments, standalone Bicep is sufficient and preferred. Check an already installed Azure CLI's Bicep support as an optional fallback. LocalStack activation is separate from the application's Azure identity.
- **Fail-closed layers:** L1 model assertion (primary; X16), L2 prevent real-cloud credential acquisition for emulated resources, L3 emulator-only transport, L4 rejection of unmapped public destinations, L5 no deployment-state cache. A local token request is distinct from a public discovery attempt.
- **First proof.** In X14, local ARM deployment succeeded but both managed workloads stayed in `Starting`. In X14b both read back their Blob data after the pipeline completed the replacement task. This qualifies neither stock health nor `WaitFor` nor RBAC. Test Queue, Table and a different output shape separately.
- **Activation and access.** A missing required LocalStack Azure token means resource `FailedToStart` and no container. Verify local ARM access after activation and before deployment. Report entitlement denial separately from a wrong HTTP authority or unreachable ARM. Never send LocalStack activation settings to Floci Azure.
- **Identity and roles.** Qualify each image's supported local authentication path with the unchanged workload. Verify the provisioner and AppHost health independently. Do not implement an identity provider or role enforcement in Hosting. Document incomplete RBAC per version; it alone does not block preview. Required operations and isolation still gate preview.
- **Network and TLS.** Verify host and container callers with allocated host ports and no manual hosts-file changes. Scope any additional trust to the caller; never bypass TLS checks or change machine-wide trust. Compare preserved authority with mapped local endpoints on each vendor.
- **Evidence still needed** (internal evidence, “Aspire 17 experiments”, X19–X21):
  - **X19** was inconclusive. Use identical Blob names with distinct payloads on Azurite and the adopted account. Verify each backend independently.
  - **X20** showed dynamic address advertisement and normal TLS routing. The account failed to finish provisioning. Demonstrate host and container Blob I/O on the provisioned account without requiring a fixed host port.
  - **X21** obtained local tokens on both emulators but observed public identity discovery attempts. Prove an isolated identity or signed configuration from host and container before claiming local-only access.
  - Exercise the AppHost health client separately from the workload. A scoped offline settings experiment did not exercise a real health check. Stop the emulator and check that health fails and dependent readiness is withheld. Keep user and Azurite checks intact. Exercise `WaitFor` and RBAC independently, including a denied operation.
  - Preserve existing resource declarations when toggling the emulator. Inspect disabled and publish models without contacting Azure. Do not enable shared keys globally or choose a default identity scheme based on token issuance alone.
- **Release channel.** Preview only after both Azure backends qualify and the W7 mixed-cloud matrix passes. Record remaining capability limits per vendor.
- **Upstream:** track public ARM endpoint and credential options in Aspire's Azure provisioning (W9). Retire any adapter or local deployer when the public path passes the same isolation and provisioning checks.

### FL — Floci backends for AWS and Azure

Owner decision, 2026-11-28: Floci ships as a backend inside each cloud package ([ADR 0002][adr2]). Tasks 1–3 merged: AWS in [#62](https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/62), Azure in [#63](https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/63). AWS readiness and typed services merged in [#64](https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/64).
- **AWS:** as a plain image override, Floci 2.5.0 passed 24, failed 2 and did not run 8 of the 34 W1 integration tests (X10). Both failures expected LocalStack lazy loading. The [Client matrix](https://github.com/localstack-dotnet/localstack-dotnet-client/actions/runs/46273479790) subsequently exercised Floci in CI. Hosting still needs a dedicated backend with no activation token and its own health, address, inventory and command behavior.
- **Required services:** wait for initialization, then check the distinct external status keys requested. `running` on Floci means enabled. Do not disable other services or substitute CLI or configuration keys. At the tested pin STS, Signin and EC2 Instance Connect have mappings but no visible status. Reject explicit requirements for them before startup; leave ordinary SDK use alone. Recompute visibility from the same verified source snapshot on refresh.
- **Network views:** recheck the current Floci AWS tag before assuming the 2.5.0 limitation. Test the configured endpoint and direct use of the returned queue URL from both networks. Prefer an Aspire-native solution for both. If one advertised URL cannot serve both, default to the allocated host address and document the container limitation. No new public address selector.
- **AWS logging and persistence:** verify lossless mappings for shared `LogLevel` values, keeping vendor-specific levels available through native settings. Qualify `WithDataVolume()` by recreating the container with the same volume and reading the data back. Document service and license limits. A persistent container lifetime alone is insufficient.
- **Floci-specific features:** keep service switches on `WithEnvironment` and use the explicit socket helper. Evaluate the web UI under W4. A state reset affects the whole instance: expose it only as a confirmed dashboard action.
- **Azure:** the Floci Azure experiments preserved the advertised HTTP host while connecting to a local peer (X11), or used an explicit local account path with anonymous HTTP (X15). X21 tested HTTPS with container-local trust but still observed public discovery. Repeat the full managed path on the selected tag. X20 measured LocalStack Azure, not Floci.
- **Entry names:** `AddLocalStack`, `AddFlociForAws`, `AddLocalStackForAzure` and `AddFlociForAzure` are the selected AppHost names. Verify co-installation with `CommunityToolkit.Aspire.Hosting.Floci` (`AddFlociAws`, `AddFlociAzure`); check its type names for CS0104.
- **CommunityToolkit Floci:** that package's Floci resource in the same AppHost as ours counts as a second emulator for that cloud and is rejected before start. Contributing the bridge to the toolkit stays an option for later.

### W8 — Discoverability

- README and playgrounds show the 17.0 journeys. The old playground vision (meaningful end-to-end journeys, visible capabilities) applies; service-flow candidates such as S3 ingestion and fan-out (O01), a Kinesis worker (O08) and AgentCore with local business data (O09) are playground candidates, not selected.
- An `integrationSources` recipe in the README, and an aspire.dev integration page with C#, TypeScript and Go tabs (outward; approval at PR time).
- The 13.x-to-17.0 upgrade guide assembled from the W2 and W3 entries.
- **Marketing and search plan:** internal evidence, 2026-11-28, "Floci visibility plan for the LocalStack .NET family". It proposes package metadata, repository settings, outreach and a check that keeps the capability tables true. Every outward step waits on the owner decisions listed under Open decisions.
- Public copy names the backends and does not count them.

### W9 — Upstream

Upstream Watch in the repository owns measurements and closing triggers. Filing and opening PRs need the owner's approval.
- **`aws/integrations-on-dotnet-aspire-for-aws`:** a PR for an endpoint and credentials seam on `IAWSSDKConfig` or the CDK uploader factories. Once merged it deletes the process-global SDK hooks and the type sniffing. Watch #255 (Aspire 17), #246 (run-mode `-local` CDK stack, which the AWS bridge must route) and #247 (Lambda Test Tool 0.16.0). Release note: AWS 13.7.4 is compiled against Aspire 13.6.5; the trusted pair is the Aspire 17 runtime gate.
- **Carried from WS11:** the Lambda Test Tool bundled-SDK signing draft (correct its explanation per Upstream Watch before sending); the API Gateway same-Lambda route-key overwrite (needs a minimal HTTP reproduction before filing); the S3 removal helper that calls the creation helper (verify synth and event behavior and search for duplicates first).
- **Aspire:** public ARM endpoint and credential options for Azure provisioning (AZ). Draft: link running run-mode provisioning to application shutdown, so stopping the AppHost cancels the deployment (Upstream Watch).
- **Aspire startup ordering:** seek an awaited hook after hosted services finish `StartingAsync` and before orchestrator preparation. Verify that a failure stops orchestration before replacing the ordering used for late inspection and image selection.
- **CDK asset manifest selection:** draft an issue only if W7's asset scenario fails on both backends.
- **Slopwatch** [dotnet-slopwatch#168][slopwatch168]: `analyze` support for the failure threshold and path exclusions in repository config.

## Where the old workstreams went

The 13.6.0-era IDs (WS0 to WS11, opportunity cards O01 to O12, and the old `todo.md` note IDs) map to the new workstreams as follows. Items that closed say why.

| Old item | New home or reason it closed |
| --- | --- |
| WS0 analyzer modernization | Done before 13.6.0 (`80c9566`) |
| WS0.5 analyzer arbitration | W1 remaining |
| WS1 package update | W1 (Aspire 17, AWS 13.7.4, net10 and net11) and routine maintenance |
| WS1.5 CDK asset routing | Done in 13.4.0; the SDK hooks it added stay under the workaround conditions until W9 |
| WS2 Aspire/AWS modernization | Done in 13.4.0 |
| WS3A AppHost API boundary | Done in 13.6.0; its deprecated surface removed in W1; its overloads replaced by W2's single entry method |
| WS3B bare explicit references | Done in 13.6.0; regression carried in W7 |
| WS3B imports, outputs, construct references | W3 resource kinds (O02, O03) |
| WS3B target-aware helper attachment | W3 event-source kinds; selective per-resource routing closed by [ADR 0003][adr3] (no hybrid) |
| WS3B app-like resource coverage | RR (host processes by reach, containers by signal) |
| WS3B ownership and lifecycle | W2 (bootstrap per emulator, registration at BeforeStart, restart-safe wiring); global asset-hook isolation is safe under one AWS emulator per AppHost and is removed by W9 |
| WS4 #24 | W2 endpoint views |
| WS4 #34 | Done in 13.6.0; regression carried in W7 |
| WS4 #35 | W2 (`DOCKER_HOST` only with the socket) |
| WS4 SDK signing restrictions | Upstream Watch and W9 |
| WS5 shared runtime matrix, scratch storage, CI evidence, fixed waits | Done in 13.6.0; extended to net10 and net11 in W1 |
| WS5 packed-package pair, redirect timeout, Windows and macOS cancellation, test-quality items | W7 |
| WS5 reflected-type guards | W2 (typed internal-type table; `ConstantsTests` is the contract test) |
| WS5 Client Trusted Publishing scope | Cross-repository dependency section |
| WS6 container-options immutability, container capability exposure | Closed by W2: mirror properties removed in favour of Aspire's own APIs |
| WS6 CDK bootstrap ordering, environment-callback timing | W2 |
| WS6 helper dispatch duplication | W3 (one code path per resource kind) |
| WS6 helper visibility | W4 (`ExcludeFromMcp`, hidden helpers) |
| WS6 health checks | W2 shared health scheduling; lazy and eager meaning kept; Floci differences under FL |
| WS6 Client warning noise and no-SSO experience | W3 native CloudFormation client and RR identity ownership (O06) |
| WS6 positional `null` ambiguity | Fixed in W1; removed structurally by W2 |
| WS6 eager-service error wording | W2 |
| WS6 package identity | W1 |
| WS6 CDK global ownership | W9 seam; until then one AWS emulator per AppHost ([ADR 0003][adr3]) |
| WS6 parked Client session helpers | Closed: W3 removes the Client dependency |
| WS7 #25, activation and onboarding | Done in 13.6.0; W2 makes activation a secret parameter and stops on a missing token |
| WS7 runtime qualification, platform migration effects, CDK bootstrap maintenance | W7 (the CDK template gate landed in W1, [#55][pr55]) |
| WS7 native and licensed capabilities | W7 entitlement checks; persistence and lifetime through Aspire's APIs in W2; `WithDockerSocket` in W2 |
| WS8 HQ / developer workbench, dashboard and toolbox | W4 |
| WS8 #26 | W6 |
| WS8 real-AWS links versus routing | W3 native CloudFormation client (X4) |
| WS8 eager-loading playground, service-flow opportunities | W8 playground candidates |
| WS9 documentation | Each workstream owns its docs; W8 assembles the upgrade guide |
| WS10 TypeScript AppHost, Go | W5 |
| WS10 catalog discovery and package strategy | W8 and ADR 0002 |
| WS10 modern Aspire mechanisms | W2 and W4, where a journey needs them |
| WS11 upstream reports | W9 |
| O01 S3 ingestion and fan-out | W8 playground candidate; W4 commands (SNS publish, SQS send) |
| O02, O03 construct, output and imported-stack references | W3 |
| O04 seeded readiness | W6 |
| O05 Client and native SDK lanes | W3 connection styles (selected) |
| O06 no SSO surprises | W3 and RR |
| O07 FILE and ZIP assets | W7 CDK asset scenario on both AWS backends |
| O08 Kinesis worker | W8 playground candidate, not selected |
| O09 AgentCore | W3 endpoint exemption; W8 playground candidate |
| O10 deployment-artifact drift | W7 candidate (X8), not selected |
| O11 backend explanation | W4 backend panel |
| O12 TypeScript authoring | W5 |
| Notes 1 and 16 (dashboard, viewer) | W4 |
| Note 2 (redirect DynamoDB Local) | Still rejected; W2's composition guard now rejects an AWS emulator with DynamoDB Local ([ADR 0003][adr3]) |
| Note 3 (public `CreateServiceConfig<T>()`) | Closed with the Client dependency (W3) |
| Note 4 (container-options immutability) | Closed by W2 |
| Notes 5 and 6 (Lambda debugging, Pro support) | W7 entitlement checks; no separate edition |
| Notes 7 and 9 (Client host and port as source) | Closed: Aspire allocates endpoints; W2 endpoint views |
| Note 8 (callback tests) | W7 |
| Note 10 (Client options on `AddLocalStack`) | Done: removed in W1 |
| Notes 11 to 13 (unit review, integration enrichment, slow grouping) | W7 |
| Note 14 (reflected-type guards) | W2 |
| Note 15 (Client AWS config warning) | W3 and RR |
| Old decision: image tags | Selected for 13.6.0; refresh in W7 |
| Old decision: legacy and token design, shared matrix, trusted CI | Done in 13.6.0 |
| Old decision: TypeScript scope, migration communication | W5 and W8 |
| Old decision: persistence, socket and offline policies | W7 and W2 |
| Old decision: .NET 8/9 end of support | Closed: 17.0 targets net10 and net11 (W1) |

## Open GitHub issues

Snapshot of `localstack-dotnet/dotnet-aspire-for-localstack`, polled 2026-11-28: seven open issues targeted by the 17.0 workstreams. Check delivery of the relevant package before closure. AWS stable alone does not resolve Azure #18. Each closing comment needs the owner's approval.

| Issue | Topic | Workstream | Planned disposition |
| --- | --- | --- | --- |
| [#12][i12] | `IResourceWithEndpoints` instead of `IResourceWithConnectionString` | W2 | Fixed per [ADR 0007][adr7]: emulators expose endpoints and stop implementing the connection-string interface |
| [#18][i18] | LocalStack for Azure | AZ | Verify typed provisioning and application readback for the preview |
| [#24][i24] | `LOCALSTACK_HOST` and container port mismatch | W2 | Fixed by consumer network views for every injected URL |
| [#25][i25] | Current image requires an auth token | W7 | Fixed in 13.6.0; closed after 17.0 qualifies its current default and the missing-token stop |
| [#26][i26] | Initialize an SES email identity | W6 | Verify native script mounting and document a local replacement for the reported callback |
| [#34][i34] | Shared health-check name | W7 | Fixed in 13.6.0; closed after its regression passes on 17.0 |
| [#35][i35] | `DOCKER_HOST` without the socket | W2 | Fixed: `DOCKER_HOST` only with the Docker socket |

## Open decisions

Startup initialization and the release criteria were decided on 2026-12-19 (W6 and Release direction).

- **LocalStack `WithDataVolume` cut:** [#62](https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/62) dropped it after the Q21 diagnosis found truncated S3 reads after a container replacement (FL). Lead recommendation: ratify the cut and keep the defect in Upstream Watch.
- **LocalStack Azure workload authentication:** `localstack/localstack-azure:2026.12.0` provisions through ARM but has no data-plane MSI route (AZ, [#66](https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/66)). Lead recommendation: shared-key connection strings for LocalStack Azure only, leaving Floci Azure on workload identity and keeping shared keys off globally.
- **Marketing and search:** review the remaining channel, metadata and outreach choices before each outward action. Keep migration and scenario documentation moving with the code. Recheck the evidence for each product before announcing support.

## Inbox

New ideas land here and move to an owning workstream when groomed.

- **AWS Emulator (`aws/aws-emulator`)** is not a backend of this package ([ADR 0002][adr2]). An official Aspire integration for it belongs in `Aspire.Hosting.AWS`. If one ships, an AppHost that declares it with this package's AWS emulator has two AWS emulators and is rejected before start; that guard rule is added when the AWS type exists.
- **Real-cloud hybrid** within the same cloud is explicitly unsupported ([ADR 0003][adr3]). The other cloud may independently use its ordinary configuration.
- **Compose publishing for CI** (old inbox): emulator resources are excluded from publish output in 17.0, and a published AppHost describes the real clouds. Re-raise only with a concrete need.
- **GCP:** not in 17.0. The structure must not block it.

[adr]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/docs/adr/README.md
[adr1]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/docs/adr/0001-emulator-presence-auto-wires-its-cloud.md
[adr2]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/docs/adr/0002-one-package-per-cloud.md
[adr3]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/docs/adr/0003-one-emulator-per-cloud-no-hybrid.md
[adr4]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/docs/adr/0004-adopt-azure-resources.md
[adr5]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/docs/adr/0005-one-connection-style-per-workload.md
[adr6]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/docs/adr/0006-auto-wire-by-reach-inspect-everything.md
[adr7]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/docs/adr/0007-emulators-are-endpoint-resources.md
[adr8]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/docs/adr/0008-emulator-inventory-and-command-access.md
[glossary]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/GLOSSARY.md
[changelog-17]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/CHANGELOG.md
[deviations]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/docs/engineering/workflow.md#handle-deviations
[pr50]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/50
[pr51]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/51
[pr52]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/52
[pr53]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/53
[pr54]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/54
[pr55]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/55
[pr56]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/56
[i12]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/issues/12
[i18]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/issues/18
[i24]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/issues/24
[i25]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/issues/25
[i26]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/issues/26
[i34]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/issues/34
[i35]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/issues/35
[client27]: https://github.com/localstack-dotnet/localstack-dotnet-client/issues/27
[client50]: https://github.com/localstack-dotnet/localstack-dotnet-client/issues/50
[client83]: https://github.com/localstack-dotnet/localstack-dotnet-client/pull/83
[slopwatch168]: https://github.com/Aaronontheweb/dotnet-slopwatch/issues/168
