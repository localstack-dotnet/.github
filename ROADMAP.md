# LocalStack .NET roadmap

Cloud development direction updated 2026-12-19. The published baseline below was reviewed on 2026-11-28.

This is the organization view of priorities and dependencies across the LocalStack .NET projects. **Now, Next and Later are planning stages, not release promises.** A proposal or open issue needs an accepted scope before delivery; merged source, a published package and verified runtime behavior are separate milestones. Product roadmaps own detailed sequencing and acceptance criteria: the Client keeps its open work in this file, while [Aspire Hosting](roadmap/aspire-hosting.md) and [BadgeSmith](roadmap/badgesmith.md) keep theirs under `roadmap/`. Product repositories hold current behavior and canon, not roadmaps.

## Local cloud development

Keep the application’s SDK calls and infrastructure declarations when moving between local development and the cloud. A developer should be able to start an AppHost, provision local resources and use them from the application. A running container alone cannot demonstrate that journey.

Client configures AWS SDK clients and dependency injection, including the ordinary AWS path when emulation is disabled. It works independently of Aspire. Hosting connects infrastructure and workloads to the chosen emulator, including applications that use the AWS SDK directly. The [AWS Service Ledger](https://github.com/localstack-dotnet/aws-service-ledger/blob/release/1.0/README.md#consumer-contract) lets each product generate its own service identifiers and ship independently.

The flagship playground and Azure preview acceptance test use one AppHost where the same application consumes an SQS message and writes its bytes to Blob storage. Test both same-vendor and both mixed-vendor pairs. Each cloud has its own endpoint, identity and readiness checks. [Hosting acceptance](roadmap/aspire-hosting.md#w7--acceptance-and-runtime) defines the evidence required.

## Products and current baseline

| Product | Role and source of detail |
| --- | --- |
| [Client](https://github.com/localstack-dotnet/localstack-dotnet-client) | AWS client configuration for LocalStack and dependency injection. [Architecture and support boundary][client-platform]; current proposals below. |
| [Aspire Hosting](https://github.com/localstack-dotnet/dotnet-aspire-for-localstack) | AppHost integration, resources and application wiring. [Product roadmap][aspire-roadmap]. |
| [AWS Service Ledger](https://github.com/localstack-dotnet/aws-service-ledger) | Stable AWS service identities and vendor mappings. [Delivery and consumers](#shared-aws-service-catalog). |
| [BadgeSmith](https://github.com/localstack-dotnet/badge-smith) | Package and test badges; an integration consumer and deployment example. [Product roadmap][badge-roadmap]. |
| [Serverless Demo](https://github.com/localstack-dotnet/localstack-serverless-dotnet-demo) | End-to-end application examples. [Demo roadmap phases][demo-roadmap]. |

The public NuGet stable baseline at review is **LocalStack.Client 3.0.0**, **LocalStack.Client.Extensions 3.0.0** (both published 2026-10-25, [release][client-release]) and **LocalStack.Aspire.Hosting 13.6.0** (published 2026-11-15, [release][aspire-release]). The first public **AWS Service Ledger** release is **v1.1.0** (published 2026-12-20, [release][ledger-release]). Aspire Hosting 17.0 is in preview: each push to its `release/17.0` integration branch publishes a `17.0.0-preview.N` package to GitHub Packages, not nuget.org. Release and consumer planning must check the intended feed/channel again. [Client feed][client-feed], [Extensions feed][extensions-feed], [Aspire feed][aspire-feed], [Aspire changelog][aspire-changelog].

## Now — adopt Client 3.0.0 and close the image gap

### Consumer adoption of Client 3.0.0

Client 3.0.0 is the first step of the dependency graph below. A dogfood of the CI-built 3.0.0 package in the Aspire source, BadgeSmith and the OpenTelemetry demo (2026-10-24) needed no consumer code changes. The only friction was **central AWS package pins**: consumers that pin `AWSSDK.Core` or `AWSSDK.Extensions.NETCore.Setup` below the 3.0.0 minimums get `NU1605` on restore and must raise them (`AWSSDK.Core` 4.0.102.11 with Extensions). The [Client changelog][client-changelog] records the minimums. A net8.0/net9.0 consumer now resolves the `netstandard2.0` asset; the Aspire unit suite passed unchanged on net8.0/net9.0/net10.0 with it.

### Shared baseline: authenticated current-image testing

The Client side is done: its functional suite runs every scenario against the last token-free image (4.14.0) and the current calendar-versioned image (2026.12.2 on `release/3.1`, workspace CI Auth Token from an organization secret). [Client quality gates][client-quality]. Aspire 13.6.0 defaults to the current image (2026.10.6) with native activation-token support and offers the token-free 4.14.0 as an explicit legacy preset ([Aspire image declaration][aspire-image], [Aspire #25][aspire25]). **LocalStack Auth Tokens activate the platform; AWS API credentials configure/sign service requests.** Keep their setup and troubleshooting distinct. [Token documentation][auth-tokens], [AWS-compatible credentials][aws-credentials].

### Aspire Hosting 17.0

17.0 is a full release with breaking changes; 13.x gets no servicing. Stable `LocalStack.Aspire.Hosting` for AWS can ship independently of `LocalStack.Aspire.Hosting.Azure`. Azure preview requires both LocalStack and Floci for Azure. Advance Azure verification alongside AWS integration. The [product roadmap][aspire-roadmap] also covers auto-wiring, identity checks, dashboard commands and inventory, first-class TypeScript and Go AppHosts sharing the .NET implementation, and startup initialization. The [ADRs][aspire-adr] record the composition decisions.

Hosting 17.0 has no Client dependency any more and keeps the [Client connection style][aspire-adr5]. The identical endpoint and region contract is covered in the Client integration branch. Hosting can validate that behavior against Client 3.0.0 without waiting for a new Client release.

### Shared AWS service catalog

[`v1.1.0`][ledger-release] is the first public release, published from `release/1.0` on 2026-12-20 with `ledger.json`, both matrix views and `SHA256SUMS`. `1.0.0` identifies the 133 imported rows; it needs no separate public release. `v1.1.0` preserves those rows and appends 56. Seven historical identities have no current SDK client. The membership rule determines the count on each refresh.

- **Ledger:** the import, generation, verification, expansion, offline drift reporting, health-capture checks, release staging and baseline selection are integrated. Qualify new upstream versions and emulator health separately. Scheduled discovery and workflow permissions are distinct work. Releases are staged and published by hand as `docs/maintenance.md` describes.
- **Consumers:** verify a released snapshot by tag, commit, schema and checksum. Client generates `AwsService` and metadata; Hosting generates `AwsEmulatorService` and backend maps. Each product controls its own pin and image tests. Scratch enum compilations do not establish either integration.
- **Different promises:** a missing catalog row should not block ordinary Client creation. Hosting must reject an explicit readiness requirement when it cannot map or observe the service. Neither a listing nor a healthy status proves operation support.

### Client: 3.x candidates

On `release/3.1` the endpoint and signing changes, legacy-port removal, mixed-version compatibility overload and shared Floci functional scenarios are integrated. Merged on 2026-12-20: contributor builds on C# 15 with dependency servicing ([#100][client100]), and keyed registrations, options factories and session callbacks with AWS Setup registration parity ([#101][client101]). Keep consumer targets and package minimums. Check older call sites separately: for C# 12 and earlier, name the options argument when a positional null would be ambiguous.

Next: finish catalog integration, check the AWS Setup surface and behavior on pinned and canary versions, compare with 3.0.0 binaries, and verify the same candidate on Windows, under Native AOT and against all three AWS runtime profiles. The daily Core/Setup canary leaves S3 pinned: validate the S3 bucket-region contract on every proposed S3 update. Decide how to schedule that check independently of Ledger generation. Publish migration notes for every break. A passing Client scenario does not establish Hosting or Azure support.

In 3.0.0, [conflicting endpoint settings (#27)][client27] can send traffic somewhere other than the reported URL. The 3.1 integration branch honors the SDK's resolved endpoint. [Presigned S3 URLs (#50)][client50] still name AWS in proxy mode. Use an explicit endpoint: the old call argument in 3.0.0 becomes the `UseServiceUrl` configuration setting in 3.1. Neither issue gates Hosting 17.0. Follow-ups from [#83][client83]: decide whether publishing an equal or lower package version should fail instead of warning (the current policy warns); and close two CloudFormation test gaps: no test asserts that the provisioning completion task is canceled, and the per-phase polling deadline is not a cap on the total wait.

## Next — execute validated upgrades and consumer adoption

Follow the actual dependency graph: **LocalStack image → Aspire Hosting integration → BadgeSmith and applicable demos**, plus direct Client consumers. Select the latest compatible published channel and record reproducible pins; for **AWSSDK.Core**, deliberately evaluate a recent, widely downloaded compatible candidate instead of automatically choosing the highest version. The [Client maintenance playbook][maintenance-playbook] describes the review procedure.

Refresh each consumer's declared references, then separately establish the restored transitive graph and tested runtime. The checked-in baseline illustrates why each edge matters:

| Consumer | Declared LocalStack dependencies at review |
| --- | --- |
| [Aspire source][aspire-packages] | Client 3.0.0 / Extensions 3.0.0, published in [13.6.0][aspire-nuspec]. Its 17.0 work ([W3][aspire-roadmap]) removes the hosting package's Client dependency. |
| [BadgeSmith][badge-packages] | Aspire Hosting 13.4.0; Client 2.0.0 / Extensions 2.0.1. |
| [Serverless Demo][demo-packages] | Aspire Hosting 13.4.0; Client 2.0.0 / Extensions 2.0.0, with [direct application references][demo-profile-project] and an [AppHost using the older overload][demo-apphost]. |

For each accepted upgrade, qualify the relevant client creation/configuration, AppHost wiring and application scenario before widening support claims. Refresh AWS service/catalog mappings and consumer guidance as part of maintenance. Evaluate transitive audit visibility and any dependency fixes against a fresh graph, distinguishing test-only exposure from published libraries; historical pin suggestions do not establish current vulnerabilities or effective fixes. Keep migration guidance clear about v2/SDK v4 and historical version mixing without restoring [ended v1 support][client-security].

## Later — proposals retained under their product owners

| Lane | Candidate groups and boundaries |
| --- | --- |
| Client configuration | [`LOCALSTACK_HOST`, `EDGE_PORT` and `USE_SSL` (#25)][client25] will not be read: LocalStack dropped or changed them, and 3.1 follows the AWS-standard endpoint settings instead; the issue is closed. [Legacy-port removal (#26)][client26] landed on the 3.1 integration branch and needs migration guidance. Configuration parity (#32) was closed as not planned on 2026-10-25. To be considered: a public backend-listing field on the service catalog (`AwsServiceEndpointMetadata.ListedBy` with a `ListingSnapshot` that names the vendor source, version and date, possibly `[Experimental]` at first). The 3.1 plan publishes the LocalStack and Floci listing as a generated matrix document and an XML doc line, not as a typed field. |
| Aspire Hosting after 17.0 | The 17.0 workstreams target [#12][aspire12], [#18][aspire18], [#24][aspire24], [#26][aspire26], [#34][aspire34] and [#35][aspire35]. Azure #18 follows the Azure preview, independently of AWS stable. Mixing real and emulated resources within a single cloud is unsupported; using different clouds independently is allowed. GCP is outside 17.0. See [W9][aspire-roadmap] and [Upstream Watch][aspire-upstream]. |
| BadgeSmith | Qualify exact deployed artifact/source and effective hosted runtime before claiming ARM64/AL2023 or INIT/memory improvements. The [deploy-and-smoke workflow succeeded][badge-deploy]; complete provenance and performance remain unproven. Keep measurement design separate from a deferred performance CLI. Operational candidates include logging, retention/PITR, abuse controls, retries/alerts and publication/action polish. [#1][badge1] is a preventive route-buffer guard; [#4][badge4] requests CI prerelease-channel selection. [Product roadmap][badge-roadmap]. |
| Serverless Demo | Its foundation is complete in source. Lambda deployment, API Gateway, Blazor UI and modular CDK examples precede proposed tests/CI, a CloudFormation alternative and advanced multi-region/EventBridge/Step Functions scenarios in its [own phases][demo-roadmap]. The [production-deployment question (#8)][demo8] does not accept that scope or promise an AWS rollout. |

Completed repairs and rejected approaches stay in product history. In particular, Client 3.0.0 (Native AOT and reflection-free client creation on net10.0/net11.0, net8.0/net9.0 assets dropped, the two-image functional matrix, a catalog refresh), the closed draft AOT PR #49 it superseded, the Client constructor repair/Extensions 2.0.1 release and the existing SDK canary are not new backlog; the rejected pre-floor SDK compatibility track stays retired. [Client changelog][client-changelog], [compatibility ADR][factory-adr].

## Needs decision — scope and supporting repositories

- **Support and acceptance:** retain the Client [platform boundary][client-platform]. Confirm the exact release gates for AWS stable and Azure preview from [runtime evidence](roadmap/aspire-hosting.md#open-decisions). The release channels and [AWS connection styles][aspire-adr5] are decided. The products qualify image tags independently.
- **Product direction.** The [Azure preview](roadmap/aspire-hosting.md#az--azure-package) addresses [Aspire #18][aspire18] in the same repository as AWS. Keep demo examples distinct from production deployment guidance.
- **Supporting repositories:** [localstack-docs][docs-readme] contains [documentation content][docs-content] despite its starter README; maintenance/upstream ownership needs clarification before README cleanup, coverage/tutorial polish or Glue/MSK examples become organization commitments. [akkadotnet-code-samples][akka-readme] credits and routes readers to Petabridge; its maintenance role is also pending. Existing inventory-change code does not become backlog merely because nearby comments say TODO.
- **Historical repositories:** archived [localstack-nuget-badge-lambda][old-badge-readme] is superseded by BadgeSmith; archived [localstack-awscli-local][old-cli-readme] preserves the old CLI wrapper. Neither is scheduled for reactivation. Historical badge queries/Gist contracts require a new consumer need before any parity work is proposed.

Update this organization view when priorities, cross-product dependencies or evidence change. Keep detailed tasks and delivered history in their owning repositories, and label source changes, package publication and runtime verification separately.

[client-platform]: https://github.com/localstack-dotnet/localstack-dotnet-client/blob/2f19e86b6448095d57a0ee31833d630f56975d33/docs/architecture/platform-and-packaging.md
[client-quality]: https://github.com/localstack-dotnet/localstack-dotnet-client/blob/2f19e86b6448095d57a0ee31833d630f56975d33/docs/engineering/quality-gates.md
[client-release]: https://github.com/localstack-dotnet/localstack-dotnet-client/releases/tag/v3.0.0
[client-feed]: https://api.nuget.org/v3-flatcontainer/localstack.client/index.json
[extensions-feed]: https://api.nuget.org/v3-flatcontainer/localstack.client.extensions/index.json
[aspire-feed]: https://api.nuget.org/v3-flatcontainer/localstack.aspire.hosting/index.json
[aspire-roadmap]: roadmap/aspire-hosting.md
[aspire-adr]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/docs/adr/README.md
[aspire-adr2]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/docs/adr/0002-one-package-per-cloud.md
[aspire-adr5]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/docs/adr/0005-one-connection-style-per-workload.md
[client83]: https://github.com/localstack-dotnet/localstack-dotnet-client/pull/83
[client100]: https://github.com/localstack-dotnet/localstack-dotnet-client/pull/100
[client101]: https://github.com/localstack-dotnet/localstack-dotnet-client/pull/101
[badge-roadmap]: roadmap/badgesmith.md
[demo-roadmap]: https://github.com/localstack-dotnet/localstack-serverless-dotnet-demo/blob/master/README.md#roadmap
[aspire-changelog]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/13.6.0/CHANGELOG.md
[factory-adr]: https://github.com/localstack-dotnet/localstack-dotnet-client/blob/2f19e86b6448095d57a0ee31833d630f56975d33/docs/adr/0002-aws-setup-constructor-compatibility.md
[aspire-image]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/13.6.0/src/Aspire.Hosting.LocalStack/Container/LocalStackContainerImageTags.cs
[auth-tokens]: https://docs.localstack.cloud/aws/getting-started/auth-token/
[aws-credentials]: https://docs.localstack.cloud/aws/connecting/credentials/
[maintenance-playbook]: https://github.com/localstack-dotnet/localstack-dotnet-client/blob/master/docs/engineering/maintenance-playbook.md
[aspire-packages]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/13.6.0/Directory.Packages.props
[aspire-nuspec]: https://api.nuget.org/v3-flatcontainer/localstack.aspire.hosting/13.6.0/localstack.aspire.hosting.nuspec
[aspire-release]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/releases/tag/13.6.0
[ledger-release]: https://github.com/localstack-dotnet/aws-service-ledger/releases/tag/v1.1.0
[badge-packages]: https://github.com/localstack-dotnet/badge-smith/blob/fdf4c4a13df477bae6d4607ecfd922469faec2cc/Directory.Packages.props
[demo-packages]: https://github.com/localstack-dotnet/localstack-serverless-dotnet-demo/blob/6bc6fdfb6fa7c2691104cfd22e4f2a89525ee29a/Directory.Packages.props
[demo-profile-project]: https://github.com/localstack-dotnet/localstack-serverless-dotnet-demo/blob/6bc6fdfb6fa7c2691104cfd22e4f2a89525ee29a/src/LocalStack.Services.ProfileApi/LocalStack.Services.ProfileApi.csproj
[demo-apphost]: https://github.com/localstack-dotnet/localstack-serverless-dotnet-demo/blob/6bc6fdfb6fa7c2691104cfd22e4f2a89525ee29a/src/LocalStack.Host/AppHost.cs
[client-security]: https://github.com/localstack-dotnet/localstack-dotnet-client/blob/2f19e86b6448095d57a0ee31833d630f56975d33/.github/SECURITY.md
[client-changelog]: https://github.com/localstack-dotnet/localstack-dotnet-client/blob/2f19e86b6448095d57a0ee31833d630f56975d33/CHANGELOG.md
[aspire-upstream]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/13.6.0/docs/upstream-watch.md
[badge-deploy]: https://github.com/localstack-dotnet/badge-smith/actions/runs/39049154134
[client50]: https://github.com/localstack-dotnet/localstack-dotnet-client/issues/50
[client27]: https://github.com/localstack-dotnet/localstack-dotnet-client/issues/27
[client25]: https://github.com/localstack-dotnet/localstack-dotnet-client/issues/25
[client26]: https://github.com/localstack-dotnet/localstack-dotnet-client/issues/26
[aspire25]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/issues/25
[aspire35]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/issues/35
[aspire34]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/issues/34
[aspire24]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/issues/24
[aspire26]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/issues/26
[aspire12]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/issues/12
[aspire18]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/issues/18
[badge1]: https://github.com/localstack-dotnet/badge-smith/issues/1
[badge4]: https://github.com/localstack-dotnet/badge-smith/issues/4
[demo8]: https://github.com/localstack-dotnet/localstack-serverless-dotnet-demo/issues/8
[docs-readme]: https://github.com/localstack-dotnet/localstack-docs/blob/2fcff49874f084fb085f36d331385e227aac3c2e/README.md
[docs-content]: https://api.github.com/repos/localstack-dotnet/localstack-docs/git/trees/2fcff49874f084fb085f36d331385e227aac3c2e?recursive=1
[akka-readme]: https://github.com/localstack-dotnet/akkadotnet-code-samples/blob/d8d1d7626e9187dfa50fae660cc68e26e897f807/README.md
[old-badge-readme]: https://github.com/localstack-dotnet/localstack-nuget-badge-lambda/blob/865e520d862b33f816f9b0aab0ee66927e782042/README.md
[old-cli-readme]: https://github.com/localstack-dotnet/localstack-awscli-local/blob/1e3b9cc7ed3bf1ed57300c11ce204ae92f7c88b2/README.md
