# Aspire Hosting roadmap

Date: 2026-11-28. Re-planned in full for the 17.0 release after the owner approved the 17.0 composition design on 2026-11-28.

This file owns Aspire Hosting's status, backlog and open decisions. The [organization roadmap](../ROADMAP.md) owns cross-product priorities. Current behavior, configuration and rules live in the [Aspire Hosting repository](https://github.com/localstack-dotnet/dotnet-aspire-for-localstack). Hard-to-reverse decisions live in its ADRs, and the words used here follow its glossary (both in review in [#56][pr56]: [ADRs][adr], [glossary][glossary]). Dated research, plans and experiments are in the organization's private archive and are cited here by date and title.

Evidence for this re-plan (internal evidence, 2026-11-28):
- "Aspire Hosting 17.0 composition design" (owner-approved 2026-11-28, sections 5, 7, 8, 8a and 10 hold the decisions);
- "Aspire Hosting 17.0 release plan" (workstreams W1 to W9 and the Azure track; the composition design supersedes it where they differ);
- "Aspire 17 experiments" (X1 to X19 and X14b);
- "Architecture review", "Aspire 17 opportunity map", "AWS delta" and "Floci AWS parity and packaging";
- "Floci visibility plan for the LocalStack .NET family" (marketing and search; owner decisions pending).

## How to use this document

This is the backlog and the agreed direction, not an implementation plan. Status refers to implementation on the integration branch `release/17.0`. **Done does not mean published.** Release history belongs in the [changelog][changelog-17]. Package, framework and image values belong to the repository's manifests; this file does not copy them.

🔜 Not started · 🔬 Design or evidence still needed · 🔨 In progress · ✅ Done on `release/17.0`

## Status

| ID | Workstream | Status | Next step |
| --- | --- | --- | --- |
| W1 | Foundation: Aspire 17, frameworks, tooling, CI, standards | 🔨 | Most items merged; package identity, analyzer policy and CodeQL remain |
| W2 | Core shape (breaking) | 🔜 | First feature PR into `release/17.0`, together with W3 |
| W3 | LocalStack.Client decoupling and connection styles | 🔜 | Lands with W2; depends on the Client's identical-value contract test |
| RR | Route by reach and the identity sentinel | 🔜 | Lands with W3 ([ADR 0006][adr6]) |
| W4 | Dashboard, commands and inventory | 🔬 | Command set narrowed by X1, X2, X3, X6 and X7; builder picks the final set |
| W5 | Any-language AppHost: TypeScript, Go, CloudFormation export | 🔬 | Export shape proven in X5 and X18; starts after W2 |
| W6 | Seed readiness (#26) | 🔜 | Starts after W2 |
| W7 | Acceptance and runtime | 🔨 | Runs throughout; packed-package scenario and CDK asset scenario are open |
| AZ | Azure package (`LocalStack for Azure`, #18) | 🔬 | X19 inconclusive; X20 and X21 not run |
| FL | Floci backends for AWS and Azure | 🔬 | AWS image override passed 24 of 34 tests (X10); backend not started |
| W8 | Discoverability | 🔬 | Waits on the marketing decisions and the package ID decision |
| W9 | Upstream | 🔬 | Drafts only; filing needs owner approval |

## Release direction

- **17.0 is a full release.** Breaking changes are allowed. The 13.x line gets no servicing. Deprecated APIs are removed (done in W1). Every workstream below is in scope; nothing in this file is a "later" candidate unless it says so.
- **Branches.** Each workstream lands as a pull request into `release/17.0` with a line-by-line review and its documentation in the same change. `master` stays on 13.6.0 until the owner merges the draft [#54][pr54].
- **Previews.** Each push to `release/17.0` publishes `17.0.0-preview.N` to GitHub Packages. The same revision must first pass the build, the trusted current and legacy runtime pair, and the packed-consumer check.
- **Stable bar: open decision** (see Open decisions). The release plan proposed: every workstream merged, the trusted pair green, and the packed-package runtime scenario passing. The owner has not approved it.
- **Composition rules** are the accepted ADRs: an enabled cloud emulator routes its cloud ([0001][adr1]); one package per cloud ([0002][adr2]); one cloud emulator per cloud and no real-cloud hybrid ([0003][adr3]); adoption of typed Azure resources ([0004][adr4]); one connection style per workload ([0005][adr5]); route by reach and inspect every workload ([0006][adr6]); emulators are endpoint resources ([0007][adr7]). This roadmap tracks their implementation.
- **Working principle:** no workaround and no shortcut; best practice, pragmatically. A workaround needs the four conditions in the repository's [deviation rules][deviations]: proven seam absence at the pinned source, an upstream issue or PR (W9), a contract test, and a removal condition in Upstream Watch.
- **Order** (composition design, section 11): W2 and W3 on the AWS package first; then the Azure package and the Floci backends; then W4, W5 and W6 in parallel; W7 throughout; W8 and W9 near the end.
- **Outward actions need the owner's approval:** issue comments and closes, upstream issues and PRs, aspire.dev, GitHub settings, publication.

## Cross-repository dependency

- **A LocalStack.Client contract test for the identical-value case is a prerequisite of Hosting 17.0.** On the LocalStack.Client connection style, Hosting 17.0 also sets the standard AWS endpoint and region settings to the same emulator and region as the `LocalStack__*` settings, so plain AWS SDK code in a .NET project reaches the emulator instead of the real cloud ([ADR 0005][adr5]). The published Client 3.0.0 already routes and signs correctly in that case: 12 of 12 passed across LocalStack 4.14.0, the authenticated current runtime and Floci 2.5.0, on both Client factories (measured 2026-11-28). The Client repository is adding a contract test that pins this behavior on every AWS backend. No new Client release is needed for Hosting 17.0.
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
- **Package identity.** CI supplies `PackageId=LocalStack.Aspire.Hosting` in two workflows, and the consumer check repeats it as a constant; the project file does not own it. Move ownership into the project file. The final ID depends on the package ID decision.
- **Analyzer arbitration review** (old WS0.5). Derive a policy for this repository's analyzers: shipped defaults, overrides with reasons and removal triggers, scoped test exceptions. The analyzers are already installed; this is a policy review, not a missing-package task.
- **CodeQL quality.** A July run reported low call-target coverage under `build-mode: none`. Re-check before proposing a change.
- **ADRs and glossary** ([#56][pr56]) in review. After merge, the repository's references to the old workstream IDs (WS6 in the hosting model and Upstream Watch, WS11 in the workflow) move to W2 and W9.
- Routine dependency maintenance continues under the repository's dependency rules.

### W2 — Core shape (breaking)

- **Entry method.** `Add…` declares the emulator and its presence is the routing decision; `UseLocalStack` is removed ([ADR 0001][adr1]). One entry method per backend, with one `Action<TOptions>` and no overloads, exported to the polyglot type system with a DTO options record. The method never returns null; the disabled state is `IsEnabled` on the resource.
- **Enable switch.** One configuration key per emulator kind. When disabled: no container, no routing, the real cloud for that cloud's resources, one startup log line. The legacy `LocalStack:*` section, `UseSsl` and `UseLegacyPorts` are removed. An explicit region beats `IAWSSDKConfig`; a session token becomes optional.
- **Concrete return types.** `IResourceBuilder<LocalStackResource>` and the matching types for the other backends; `ILocalStackResource` is deleted. Emulator resources stop implementing `IResourceWithConnectionString` and expose endpoints; `WithReference(emulator)` stays as the container routing signal and dashboard edge (#12, [ADR 0007][adr7]). The builder records how polyglot AppHosts read the URL and region without a connection string.
- **Container options.** The `LocalStackContainerOptions` mirror properties are removed in favour of Aspire's own APIs: lifetime, volumes, bind mounts, image, pull policy, environment. This closes the old container-options immutability question and the container-capability exposure question.
- **Vendor-specific fluent methods** stay: `WithAuthToken`, `WithLegacyRuntime`, `WithEagerServices(params string[])`, `WithDockerSocket`, `WithLogLevel`. Service names become strings with a `LocalStackServices` constants class; the `AwsService` enum goes. The eager-service error stops saying a service is unsupported by LocalStack when only a Client name mapping is missing.
- **Activation.** The token is always a secret `ParameterResource`; the callback-regeneration guard is deleted. A backend that needs a token and has none stops the AppHost before start and names three ways out: configure the token, `WithLegacyRuntime()`, or the Floci backend. No silent fallback to another image.
- **Registration.** Each entry method calls an idempotent bridge registration that subscribes once to the builder-phase `BeforeStartEvent`. Call order in the AppHost stops mattering (X17).
- **Composition guard** runs first in that subscription and rejects forbidden combinations before DCP starts ([ADR 0003][adr3]): two emulators for one cloud (including another package's emulator resource for that cloud), an AWS emulator with DynamoDB Local, and a resource bound to the other cloud's emulator.
- **Deferred wiring** registered once at construction time, so dashboard restarts do not duplicate it. Callback precedence is set deliberately (old WS6 environment-callback timing).
- **Endpoint views.** `LOCALSTACK_HOST` and every injected URL come from the consumer's network view (#24).
- **CDK bootstrap** inserted before the first AWS resource and named per emulator, tested in both registration orders (X17). Replaces the Remove/Insert ordering.
- **`DOCKER_HOST`** only with the Docker socket (#35).
- **Reflection on AWS internal types** stays under the workaround conditions: a typed internal-type table, `ConstantsTests` as its contract test, removal through W9.
- **Publish mode.** Emulator resources are excluded from publish output; adoption, the guard and wiring run in run mode only. A published AppHost describes the real clouds.
- **Migration.** Each breaking PR adds its before/after example to the 13.x-to-17.0 upgrade guide, linked from the changelog's `Removed` section and the release notes. No analyzer or code fix.

### W3 — LocalStack.Client decoupling and connection styles

- **Remove the `LocalStack.Client` package reference** ([ADR 0005][adr5]). The nine `LocalStack__*` setting names become internal constants, so apps that use the Client keep working without the hosting package pulling it in. This closes the old parked item about exposing Client session helpers.
- **Native CloudFormation client** (`ServiceURL` plus `AuthenticationRegion`). X4 showed the AWS provisioner replaces snapshot URLs and its console-link guard reacts to the Client proxy's AWS-shaped endpoint. The native client removes the real-AWS console links, which was the owner-reported navigation defect.
- **Connection styles, one per workload.** LocalStack.Client style (`LocalStack__*`, plus the standard AWS endpoint and region settings with identical values) or AWS SDK style (`AWS_ENDPOINT_URL` in the workload's network view, region, credentials, and `LocalStack__UseLocalStack=false`), or contained. Defaults: .NET projects get the LocalStack.Client style on every AWS backend; every other workload gets the AWS SDK style. A global override and a per-workload `WithAwsConnectionStyle(AwsSdk | LocalStackClient | None)` exist. `None` means contained, never the real cloud.
- **One code path per resource kind:** CloudFormation template, CDK stack, imported stack, SQS event source, DynamoDB Streams event source, workload reference, and later kinds such as the run-mode `-local` CDK stack from `aws/integrations-on-dotnet-aspire-for-aws` PR #246. This absorbs the old helper-dispatch duplication item and the import, individual-output and construct-reference questions (O02, O03). Output-only and construct discovery stay separate questions inside this item.
- The endpoint-conflict warning detects only user-added keys of the other style. `AWS_ENDPOINT_URL_BEDROCK_AGENTCORE` is exempt (O09).
- **DynamoDB Streams account endpoints** on the LocalStack.Client style: X9 passed for routing and signing on both runtimes; keep `AWS_ACCOUNT_ID_ENDPOINT_MODE=disabled` as the fallback if a later SDK changes that.
- **Docs** for the AWS SDK style: the `AWSSDK.Core` floor, S3 path-style, profile shadowing, and proxy-routed API calls versus browser-facing or presigned URLs (old inbox item; Client #50).
- Both styles are tested on both AWS backends for .NET, container and JavaScript workloads, each with a competing ambient identity.

### RR — Route by reach and the identity sentinel

[ADR 0006][adr6]. One `BeforeStartEvent` sweep, run mode only, in this order:
1. AWS local tools by type: the Lambda emulator and the API Gateway emulator get credential settings and no `AWS_ENDPOINT_URL*`, because their bundled SDK mis-signs custom-endpoint requests. The two event-source pollers keep their connection styles.
2. Every host process (project, executable, language app resource) gets its connection style without a reference. No `WaitFor` and no graph edge are added.
3. A container gets a connection style only on a signal: a reference to an AWS resource, to the SDK configuration, or to the emulator. Containers that Aspire builds from a Dockerfile count as application code and need no signal (lead's call; the owner may override).
4. Every environment-capable resource gets the read-only identity sentinel, registered last. It fails that resource's start when a container without a connection style carries credentials, a profile or a credentials mount, when any workload has an `AWS_ENDPOINT_URL*` on a real AWS host, or when user-set credentials on a routed workload differ from its connection style.

On a routed workload the package owns the identity settings: it removes inherited profile selections, sets the region and `AWS_EC2_METADATA_DISABLED=true`, and keeps service-specific endpoints on non-AWS hosts. This carries the old no-SSO-surprise item (O06) and the app-like resource coverage question from WS3B. Azure applies the same rule (see AZ). Tests: 8 positive and 8 negative scenarios from the composition-API advisor memo (internal evidence, 2026-11-28), with a competing ambient identity, on both vendors.

### W4 — Dashboard, commands and inventory

The old "LocalStack HQ" vision, made concrete for 17.0: resources running inside the emulator become visible in the dashboard, the CLI and agent tools.

- **Identity:** a type label with the backend and image tag, an icon, and a backend panel (edition, version, activation, connection style, URLs per network, requested versus running services). This carries O11.
- **Commands** visible in the dashboard, the CLI and MCP. Destructive commands are UI-only and need confirmation. Evidence so far:
  - health and info: `/_localstack/info` returned the same nine keys on both runtimes (X2);
  - list resources: Cloud Control works on the current runtime and returns 501 on legacy (X1), so the inventory needs a service-native fallback or an explicit "unavailable" state, and reports empty, unavailable and failed separately;
  - SQS peek works without consuming messages, but `MaxNumberOfMessages` does not bound the result (X2), so the command must bound it itself;
  - restart one service: **dropped** unless a scoped route is found; the tested route reset every service (X2);
  - CloudFormation stack events and resources, SQS purge and send, Lambda invoke with JSON and a log tail, file upload, EventBridge put, SNS publish, and a UI-only diagnostics bundle: not yet tested.
- **Child resources per service:** predeclared and initially hidden by snapshot, shown when they have content. X7 proved this works; `WithHidden()` does not, because it hides permanently.
- **Links:** a "Manage" link to the LocalStack Resource Browser is inconclusive; anonymous deep links led to sign-in (X3). Stack links follow from W3's native client.
- **Agents:** `ExcludeFromMcp` on helper resources (old helper-visibility item). The vendor's MCP server speaks stdio only, so `WithMcpServer` cannot expose it over HTTP (X6); an HTTP bridge would be new, untested work.
- Optional: an "AWS shell" terminal behind an option (experimental Aspire API). A Mermaid resource graph in the docs.

### W5 — Any-language AppHost

- **TypeScript is supported. Go is labelled preview.** One managed export serves both (X5). The four entry methods return a usable non-null handle with `isEnabled` in both languages (X18, 24 of 24).
- ATS export with one DTO per entry method, and `IResourceWithCustomWithReference` so the core `withReference` works.
- **CloudFormation-template export** for TypeScript and Go AppHosts, which the AWS package does not export (owner decision D2 of the release plan). Scoped to templates; it may diverge if AWS adds its own.
- `EnableAspireIntegrationAnalyzers`, and a CI contract test on `aspire sdk export --language typescript|go`. X5 found that `aspire sdk export --package` needs `PackageName@Version`, not a project path.
- Generated-language acceptance: export, load, type-check, start, and enabled, disabled and reference journeys, plus existing C# consumers.

### W6 — Seed readiness

#26 and O04. Replaces the `resource.Options` route that 17.0 removes.
- Init hooks through Aspire's `WithContainerFiles` and `WithBindMount` into the emulator's ready hook directory. Health requires every init script to succeed; a completed init stage can contain failed scripts.
- `WithSeed(...)` as a child resource with a ready client configuration. Dependents `WaitFor` it. No emulator → CloudFormation → emulator wait cycle.
- #26 asks for an SES v1 email identity without a Pro license. Creating it through the SES v1 API is a LocalStack licensing matter, not a package defect. The package's answer is the init-hook and seed path plus an explanation.

### W7 — Acceptance and runtime

- **Composition matrix** (composition design, section 8): every allowed combination gets an end-to-end AppHost scenario that checks routing, identity and isolation at the real callers; every forbidden combination is rejected before start, with a recording boundary proving no provisioning attempt and no cloud call. Every scenario runs on `net10.0` and `net11.0`. LocalStack current and legacy are runtime profiles of one backend; Floci gets its own column.
- **Packed-package runtime scenario** (open since 13.6.0): run at least one real-request scenario against the packed `.nupkg` for the same SHA. Today the trusted pair runs the source projects and the packed-consumer check starts no service.
- **CDK asset scenario on both AWS backends:** FILE and ZIP byte readback, second-run reuse, `ExpectedBucketOwner` (O07). X10 found no Floci gap: the upload worked when the manifest was passed to the uploader directly. In the scratch fixture, AWS hosting 13.7.4's provisioner selected no asset manifest, which is backend-independent. If the scenario fails on both backends, root-cause it as an AWS hosting or package defect and draft the upstream issue (W9). Floci claims CDK assets only after the scenario passes on Floci.
- **Current default refresh:** qualify a November LocalStack image as the current default if it qualifies. X1 already ran the `2026.11.1` candidate for inventory controls. Include a failed-update rollback case.
- **Legacy support lifetime:** still open; decide separately from vendor backports.
- Command and inventory tests (W4) on current and legacy; polyglot tests (W5).
- **Carried from WS5:** regressions for bare explicit references, #24 and #34 stay and move to 17.0 APIs; callback coverage for `LOCALSTACK_HOST`, ordering and global hooks; assertion strength (exact env values, real outcomes) and fixture isolation (region assumptions, shared data, global-hook cleanup); bootstrap, error, cancellation and asset-security acceptance; consumer-test guidance (allocated endpoints, readiness, persistent lifetime, parallel AppHosts, packed and CPM consumers).
- **Still tracked, cause unknown:** the October redirect timeout (do not raise timeouts or add retries; a recurrence needs gateway logs from a scrubbed artifact sink); native Windows and macOS external cancellation; the old SQS failure note (unverified; needs a failing run before any classification or skip).
- **Runtime platform risks** carried from WS7: new providers, CloudFormation update and removal, old-state incompatibility, removed in-image tools, URL, DNS, TLS and signing, license cache and offline use, child runtime images. Native Lambda debugging, layers and persistence are feature-specific entitlement checks, not package editions.
- **Deployment-artifact drift checks** (O10): candidate. X8 showed Aspire's output comparer works when artifacts are placed explicitly under its root; no new comparison engine is needed. Not selected.

### AZ — Azure package

#18. A separate package in the same repository ([ADR 0002][adr2]), name per the package ID decision.
- **Adoption** ([ADR 0004][adr4]): mark each Bicep resource with `EmulatorResourceAnnotation` at builder-phase `BeforeStart` so Aspire's provisioner skips it; compile Bicep to ARM with the `bicep` CLI (a required-command check); deploy through the package's own ARM client to the emulator; validate and map outputs; complete the resource's current provisioning task from a public pipeline step. X14 and X14b proved this on Aspire 17.0.0, including the replaced completion source.
- **Service-agnostic:** no per-service list or allowlist. The emulator's coverage decides; a rejected deployment fails the start with the emulator's error, naming the resource and the backend. The package depends on `Aspire.Hosting.Azure` only; typed resource packages stay the user's dependency. Tests prove the generic path with Storage (Blob, Queue, Table) first, then a service with a different output shape, such as Key Vault or Service Bus. A per-backend capability table links each claim to its test.
- **Fail-closed layers:** L1 model assertion (primary; X16), L2 a run-mode credential provider that throws on any token request, L3 an emulator-only transport, L4 rejection of real-Azure output hosts the backend did not map, L5 no deployment-state cache.
- **Azure workload identity** (lead's call, verified by X21): the mapped endpoint plus the standard Azure Identity settings with emulator values, and the credential chain pinned to the environment credential. If X21 fails, the fallback is a run-mode Bicep override with shared-key access for emulated resources only. No client-side package is planned.
- **Experiments still open:**
  - **X19**, stock Azurite (`RunAsEmulator()`) next to adopted LocalStack Azure Storage in one AppHost: **inconclusive**, no mixed-AppHost runtime receipt yet;
  - **X20**, address mapping without a fixed port: not run. No fixed host port 4566 unless X20 proves both alternatives fail;
  - **X21**, the Azure workload identity above: not run;
  - stock Blob health, `WaitFor` and RBAC behavior on adopted resources: not covered by X14b.
- **Release channel:** open decision, after X19 and X20.
- **Upstream:** request public ARM endpoint and credential options in Aspire's Azure provisioning (W9). It would replace the package's deployer.

### FL — Floci backends for AWS and Azure

Owner decision, 2026-11-28: Floci ships as a backend inside each cloud package ([ADR 0002][adr2]). Not implemented.
- **AWS:** as a plain image override, Floci 2.5.0 passed 24, failed 2 and did not run 8 of the 34 W1 integration tests (X10). The LocalStack.Client package passed a selected slice of 10 functional cases on Floci; 40 cases were not run (X13). The backend needs its own health route and predicate, activation (none), inventory, commands and capabilities through the internal backend contract.
- **Azure:** Floci Azure advertises `*.blob.core.windows.net` and accepts explicit path-style requests on its own port (X15). Address mapping depends on X20.
- **Entry names:** proposed `AddFlociForAws` and `AddFlociForAzure`. They must not collide with `CommunityToolkit.Aspire.Hosting.Floci` (`AddFlociAws`, `AddFlociAzure`); check its type names for CS0104.
- **CommunityToolkit Floci:** that package's Floci resource in the same AppHost as ours counts as a second emulator for that cloud and is rejected before start. Contributing the bridge to the toolkit stays an option for later.
- **Courtesy heads-up:** LocalStack gets a heads-up before the public preview; the copy goes to the owner first (see W8).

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
- **Aspire:** public ARM endpoint and credential options for Azure provisioning (AZ).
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
| WS6 package identity | W1 remaining |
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
| WS10 catalog discovery and package strategy | W8 and the package ID decision |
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

Snapshot of `localstack-dotnet/dotnet-aspire-for-localstack`, polled 2026-11-28: seven open issues. All seven are planned to close in 17.0. Issues close when 17.0 reaches `master`. Each closing comment needs the owner's approval.

| Issue | Topic | Workstream | Planned disposition |
| --- | --- | --- | --- |
| [#12][i12] | `IResourceWithEndpoints` instead of `IResourceWithConnectionString` | W2 | Fixed per [ADR 0007][adr7]: emulators expose endpoints and stop implementing the connection-string interface |
| [#18][i18] | LocalStack for Azure | AZ | Fixed by the Azure package; the release channel is still open |
| [#24][i24] | `LOCALSTACK_HOST` and container port mismatch | W2 | Fixed by consumer network views for every injected URL |
| [#25][i25] | Current image requires an auth token | W7 | Fixed in 13.6.0; closed after 17.0 qualifies its current default and the missing-token stop |
| [#26][i26] | SES v1 email identity without Pro | W6 | Init-hook and seed path, plus an explanation that the SES v1 API without Pro is a LocalStack licensing matter |
| [#34][i34] | Shared health-check name | W7 | Fixed in 13.6.0; closed after its regression passes on 17.0 |
| [#35][i35] | `DOCKER_HOST` without the socket | W2 | Fixed: `DOCKER_HOST` only with the Docker socket |

## Open decisions

- **Stable bar for 17.0.** Proposed in the release plan: every workstream merged, the trusted pair green, the packed-package scenario passing. Not approved.
- **Azure release channel:** stable with 17.0 or a `-preview` package. Decided after X19 and X20.
- **Package IDs.** `Aspire.Hosting.LocalStack` and `Aspire.Hosting.LocalStack.Azure` if the Aspire team's offer to share the `Aspire.Hosting.*` prefix goes ahead; otherwise `LocalStack.Aspire.Hosting` and `LocalStack.Aspire.Hosting.Azure` ([ADR 0002][adr2]).
- **Legacy runtime support lifetime.**
- **Marketing and search** (internal evidence, 2026-11-28, "Floci visibility plan for the LocalStack .NET family", section 7):
  1. Send the LocalStack heads-up now?
  2. Is a non-affiliation line accurate, or does an open-source program license need to be disclosed instead?
  3. A nuget.org prerelease for the public preview, or previews on GitHub Packages only?
  4. Apply for a NuGet ID prefix reservation for `LocalStack.`?
  5. The answer if LocalStack asks that a package offering Floci not carry the LocalStack name.
  6. The venue for the long-form post.
  7. Whether the metadata fixes that are true today go out before 17.0 or with it.

## Inbox

New ideas land here and move to an owning workstream when groomed.

- **AWS Emulator (`aws/aws-emulator`)** is not a backend of this package ([ADR 0002][adr2]). An official Aspire integration for it belongs in `Aspire.Hosting.AWS`. If one ships, an AppHost that declares it with this package's AWS emulator has two AWS emulators and is rejected before start; that guard rule is added when the AWS type exists.
- **Real-cloud hybrid** (some resources emulated, others real) is explicitly unsupported ([ADR 0003][adr3]). This replaces the old "later candidate" entry.
- **Compose publishing for CI** (old inbox): emulator resources are excluded from publish output in 17.0, and a published AppHost describes the real clouds. Re-raise only with a concrete need.
- **GCP:** not in 17.0. The structure must not block it.

[adr]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/d65fc7c53a96eb1cce094d85974115d3cb34edba/docs/adr/README.md
[adr1]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/d65fc7c53a96eb1cce094d85974115d3cb34edba/docs/adr/0001-emulator-presence-routes-its-cloud.md
[adr2]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/d65fc7c53a96eb1cce094d85974115d3cb34edba/docs/adr/0002-one-package-per-cloud.md
[adr3]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/d65fc7c53a96eb1cce094d85974115d3cb34edba/docs/adr/0003-one-emulator-per-cloud-no-hybrid.md
[adr4]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/d65fc7c53a96eb1cce094d85974115d3cb34edba/docs/adr/0004-adopt-azure-resources.md
[adr5]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/d65fc7c53a96eb1cce094d85974115d3cb34edba/docs/adr/0005-one-connection-style-per-workload.md
[adr6]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/d65fc7c53a96eb1cce094d85974115d3cb34edba/docs/adr/0006-route-by-reach-inspect-everything.md
[adr7]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/d65fc7c53a96eb1cce094d85974115d3cb34edba/docs/adr/0007-emulators-are-endpoint-resources.md
[glossary]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/d65fc7c53a96eb1cce094d85974115d3cb34edba/GLOSSARY.md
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
