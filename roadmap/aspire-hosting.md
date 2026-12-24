# Aspire Hosting roadmap

As of 2026-12-24.

This page says what is done, what comes next and what is not decided yet. It does not repeat what other pages own:

| Question | Page |
| --- | --- |
| What works on which emulator, and which test proves it | [Feature table][table], the definition of done for 17.0 |
| How to use it | [Configuration guide][guide], [upgrade guide][upgrade] |
| What changed | [Changelog][changelog] |
| Why it is built this way | [Decisions][adr], [hosting model][model] |
| What is broken in other projects, and when our workaround can go | [Upstream Watch][upstream] |
| Priorities across the LocalStack .NET projects | [Organization roadmap](../ROADMAP.md) |

**Done means merged into `release/17.0`, not published.** Nothing here is a promise of a date.

✅ Done on `release/17.0` · 🔨 In progress · 🔜 Not started

## Release direction

- **17.0 is a full release with breaking changes.** 13.x gets no servicing. `master` stays on 13.6.0 until the maintainer merges [#54][pr54].
- **Two packages.** `LocalStack.Aspire.Hosting` for AWS becomes stable and does not wait for Azure. `LocalStack.Aspire.Hosting.Azure` is a preview. Each has LocalStack and Floci as an emulator.
- **Previews.** Each push to `release/17.0` that passes every check publishes `17.0.0-preview.N` of the AWS package to GitHub Packages. The Azure package gets its previews the same way next.
- **AWS stable needs** all checks green on the same commit, on both target frameworks: Floci, the older LocalStack image, the current one, and a real request through the built package. It also needs the upload of CDK files, which waits for a [decision](#open-decisions).
- **The Azure preview needs** Storage with blobs, queues and tables and one other service on each Azure emulator, and one app that uses AWS and Azure together. All of this works. What is left is to publish it.

## Status

| ID | Workstream | Status | What is left |
| --- | --- | --- | --- |
| W1 | Foundation | 🔨 | [CodeQL](#w1--foundation) |
| W2 | One line that declares the emulator, in any order | ✅ | |
| W3 | No dependency on LocalStack.Client; a choice of connection styles | ✅ | |
| RR | Programs are pointed at the emulator without a reference, and real keys and addresses are refused | ✅ | |
| W4 | Dashboard and commands | 🔨 | [Commands for Azure, links, a shell](#w4--dashboard-and-commands) |
| W5 | AppHosts in TypeScript and Go | 🔨 | [CDK stacks, Azure on LocalStack](#w5--apphosts-in-typescript-and-go) |
| W6 | Data that exists before the apps start | ✅ | |
| W7 | Acceptance and runtime | 🔨 | [CDK files, packages, test gaps](#w7--acceptance-and-runtime) |
| AZ | Azure package | 🔨 | [Tests of LocalStack Azure in CI, a published preview](#az--azure-package) |
| FL | Floci as an emulator for AWS and Azure | ✅ | A newer Floci version, see [W7](#w7--acceptance-and-runtime) |
| W8 | Being found | 🔨 | [README, listings](#w8--being-found) |
| W9 | Upstream | 🔨 | [Reports and drafts](#w9--upstream) |

✅ says that the planned work is merged. The [feature table][table] still names the smaller gaps in the proof, row by row.

## What is left

### W1 — Foundation

- **CodeQL:** a run in July found few call targets, because it does not build the code. Look at it again before changing anything.

### W4 — Dashboard and commands

The dashboard shows what is inside an emulator, for AWS and for Azure, and a command lists it. Its Azure rows have no link to the real Azure portal. On AWS, more commands look at messages, send, upload, invoke, create a queue or a bucket, and empty a queue. The rules are in [ADR 0008][adr8].

- **More commands for Azure** are part of 17.0.
- **Next:** a link to the vendor's own page for exactly this emulator, and a local shell for Azure.

### W5 — AppHosts in TypeScript and Go

Both languages declare every emulator, deploy a CloudFormation template and use Azure Storage on Floci. Left:

- A CDK stack that is written in the AppHost's own language. Aspire cannot hand it over today; the [guide][guide-polyglot] shows a way with `cdk synth`.
- Azure resources on LocalStack.

### W7 — Acceptance and runtime

- **Files of a CDK stack.** `Aspire.Hosting.AWS` does not upload them, on any emulator, so a stack that needs them fails. AWS has our [report][aws259] with the offer of a pull request.
- **Packages.** Both built packages run in AppHosts of their own on every pull request, together and with Floci. The previews of the Azure package are decided and come next.
- **Floci 2.7.0** in place of 2.5.0. It needs a new release of the [AWS Service Ledger](https://github.com/localstack-dotnet/aws-service-ledger), because the list of services comes from there.
- **The current LocalStack image.** Check the newest version before the release, and only then change the default.
- **One cloud local, the other one real,** in both directions: allowed, and not tested yet.
- **Not explained yet:** a timeout of a redirect in October, and an old note about a failing SQS test. Both need a new failing run before anybody changes code, raises a timeout or skips a test.

### AZ — Azure package

Apps use Aspire's own resources and the normal Azure clients, on the machine and in a container: blobs, queues and tables on both emulators, Key Vault on LocalStack and AI Search on Floci. One app can use AWS and Azure together, with every pair of emulators. The
[guide][guide-azure] says what does not work, such as Key Vault on Floci. Left for the preview ([#18][i18]):

- **LocalStack Azure in CI.** Its tests pass by hand today, for all of these services and for AWS and Azure in one app; the [feature table][table] says why.
- **A published preview,** see [W7](#w7--acceptance-and-runtime).

Every other Azure service can be declared, but was not tried.

### W8 — Being found

- A README that shows both emulators and both clouds.
- `aspire add` [does not find our packages][upstream-add].
- A page on aspire.dev with C#, TypeScript and Go.
- Package metadata and announcements, see [open decisions](#open-decisions).

### W9 — Upstream

[Upstream Watch][upstream] describes each problem and links the reports. Nothing is sent without the maintainer's word.

- **Reported:** files of a CDK stack ([aws 259][aws259]), the old Lambda test tool ([aws 258][aws258]), folders that the CDK leaves behind ([jsii 5386][jsii5386]), two AppHosts that create the same file ([aspire 23528][aspire23528]), links to the real Azure portal ([aspire 23584][aspire23584]), and two gaps of Key Vault on Floci ([floci-az 1067][floci1067], [1068][floci1068]).
- **Drafts, not sent:**
  - AWS integration: a setting for the endpoint and the keys in `IAWSSDKConfig` or in the upload of CDK files; the API Gateway tool that overwrites a route when one function has several; the S3 removal helper that calls the creation helper.
  - Aspire: a public setting for the address and the login of Azure deployments; stopping the AppHost should cancel a running deployment; a hook after the hosted services have started and before the orchestrator prepares.
  - LocalStack Azure: tokens of a managed identity under the emulator's own name.

## Open GitHub issues

17.0 resolves these. They close when the package that contains the fix is published.

| Issue | Topic |
| --- | --- |
| [#12][i12] | The emulator exposes endpoints and no connection string |
| [#18][i18] | Azure; closes with the Azure preview, not with AWS stable |
| [#24][i24] | `LOCALSTACK_HOST` and the port |
| [#25][i25] | The activation token of the current image |
| [#26][i26] | An SES identity before the apps start; the [guide][guide-startup] shows how |
| [#34][i34] | Two emulators with one name for the health check |
| [#35][i35] | `DOCKER_HOST` without the Docker socket |

## Open decisions

- **CDK files before AWS stable.** If AWS has not fixed the upload when everything else is ready: does 17.0 ship without it, or does our package upload the files itself?
- **`WithDataVolume` for LocalStack.** It was removed, because LocalStack returned incomplete S3 files after its container was replaced. Recommendation: confirm the removal and keep the [entry in Upstream Watch][upstream-s3].
- **Announcements and package metadata:** which channels, and when.

## Not in 17.0

- **A part of one cloud local and another part real** ([ADR 0003][adr3]).
- **An emulator in the published output,** for example for CI. Published output describes the real cloud.
- **GCP.** The structure must not block it.
- **AWS's own emulator (`aws/aws-emulator`)** as an emulator of this package ([ADR 0002][adr2]). An integration for it belongs in `Aspire.Hosting.AWS`.

[Earlier versions of this page][history] hold the plan of November and December 2026 with its experiments, and the table that maps the older IDs (WS0 to WS11).

[table]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/docs/feature-table.md
[guide]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/docs/CONFIGURATION.md
[guide-azure]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/docs/CONFIGURATION.md#azure-emulators-preview
[guide-polyglot]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/docs/CONFIGURATION.md#a-cloudformation-template-in-typescript-or-go
[guide-startup]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/docs/CONFIGURATION.md#startup-initialization
[upgrade]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/docs/UPGRADING.md
[changelog]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/CHANGELOG.md
[adr]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/docs/adr/README.md
[adr2]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/docs/adr/0002-one-package-per-cloud.md
[adr3]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/docs/adr/0003-one-emulator-per-cloud-no-hybrid.md
[adr8]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/docs/adr/0008-emulator-inventory-and-command-access.md
[model]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/docs/architecture/hosting-model.md
[upstream]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/docs/upstream-watch.md
[upstream-add]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/docs/upstream-watch.md#live-aspire-add-does-not-find-our-packages
[upstream-s3]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/blob/release/17.0/docs/upstream-watch.md#live-localstack-does-not-return-s3-object-bytes-after-a-graceful-container-replacement
[history]: https://github.com/localstack-dotnet/.github/commits/main/roadmap/aspire-hosting.md
[pr54]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/pull/54
[aws258]: https://github.com/aws/integrations-on-dotnet-aspire-for-aws/issues/258
[aws259]: https://github.com/aws/integrations-on-dotnet-aspire-for-aws/issues/259
[jsii5386]: https://github.com/aws/jsii/issues/5386
[aspire23528]: https://github.com/microsoft/aspire/issues/23528
[aspire23584]: https://github.com/microsoft/aspire/issues/23584
[floci1067]: https://github.com/floci-io/floci-az/issues/1067
[floci1068]: https://github.com/floci-io/floci-az/issues/1068
[i12]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/issues/12
[i18]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/issues/18
[i24]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/issues/24
[i25]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/issues/25
[i26]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/issues/26
[i34]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/issues/34
[i35]: https://github.com/localstack-dotnet/dotnet-aspire-for-localstack/issues/35
