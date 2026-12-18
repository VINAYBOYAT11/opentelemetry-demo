# Astronomy Shop on Amazon EKS

I deployed the OpenTelemetry Astronomy Shop microservices on Amazon EKS as a hands-on DevOps project. The application is from the [upstream OpenTelemetry Demo](https://github.com/open-telemetry/opentelemetry-demo). My work in this fork was adapting its container images and Kubernetes configuration for AWS, provisioning the EKS environment, and building service CI/CD automation.

## Deployment walkthrough

| Stage | What I did | Where to look |
| --- | --- | --- |
| 1. Run the application locally | Started with the Docker Compose deployment to understand and validate the services before moving to a cluster. | [Compose configuration](docker-compose.yml) |
| 2. Prepare the images | Built and tagged the images needed for the AWS deployment, published images to Amazon ECR, and updated the deployment configuration to use the registry images. | [Image publishing script](local_to_ecr.sh) · [Image list](list_images.txt) |
| 3. Provision the AWS environment | Used Terraform to provision the infrastructure for Amazon EKS. | [EKS infrastructure](eks/) |
| 4. Deploy the application | Configured Kubernetes access to the EKS cluster, deployed the Astronomy Shop services, and checked that the application was running. | [Kubernetes manifests](Kubernates/) |
| 5. Validate and release app services | Added five independent AWS-free build and application-behavior workflows. Each service workflow can manually promote its tested image and optionally roll it out to its existing EKS Deployment. | [Product Catalog](.github/workflows/test.yml) · [Payment](.github/workflows/payment.yml) · [Currency](.github/workflows/currency.yml) · [Email](.github/workflows/email.yml) · [Shipping](.github/workflows/shipping.yml) |

### Five-service CI/CD

The historical EKS deployment covered the full Astronomy Shop; these workflows do not validate or redeploy that full shop. Each service has an independent pull-request, `Main-2` push, and manual workflow. Together they build and run **Product Catalog, Payment, Currency, Email, and Shipping** as five distinct application services. Their checks exercise Product Catalog `ListProducts`, Payment `Charge` (with the repository's local flagd fixture), Currency `Convert`, Email's health and order-confirmation HTTP endpoints, and Shipping `GetQuote` (with a local quote-service fixture). The service Dockerfiles are built from the repository root, matching their Docker Compose contexts. Kubernetes readiness probes use each service's gRPC health implementation or Email's `/health` endpoint. The workflows share a reusable release workflow for manually gated ECR/EKS operations.

The PR and push jobs have read-only repository permissions and do not configure AWS credentials, call AWS, publish images, provision resources, or connect to a cluster. Local smoke tests use disposable containers and fixtures; they do not represent a live EKS validation.

| Manual option on `Main-2` | What happens |
| --- | --- |
| Neither box selected | Run that workflow's service-specific build and AWS-free runtime check only. |
| `publish_image` | Promote the exact image artifact that passed that check to ECR Public, verify its image ID, and record its digest. No cluster change. |
| `deploy_to_eks` | Promote that same tested image, deploy it by digest to that workflow's existing workload, wait for readiness/rollout and call its service-specific behavior check. If rollout or the check fails, restore the previous image and verify recovery. Updates to the same service are serialized. |

Before enabling a cloud run, dispatch the service's own workflow and configure GitHub OIDC plus the publish variables `AWS_ROLE_ARN`, `AWS_ECR_PUBLIC_ALIAS`, and `AWS_ECR_PUBLIC_REPOSITORY`. For deployment, configure the `eks-demo` GitHub environment with `EKS_DEPLOY_ROLE_ARN`, `EKS_AWS_REGION`, `EKS_CLUSTER_NAME`, and `EKS_NAMESPACE`. Restrict that environment to `Main-2`; configure approval protection if available. The deployment role needs `eks:DescribeCluster` and namespace-scoped Kubernetes access to read and patch the service Deployment, read its pods, and port-forward to the service container. The runner needs network access to the cluster API. The reusable release workflow updates an existing workload; it does not provision AWS infrastructure.

#### AWS-free validation performed for this change

These are local container checks, not a live EKS deployment. The GitHub Actions workflow was not manually dispatched.

| Service | Build and code checks | Runtime result |
| --- | --- | --- |
| Product Catalog | `go build ./...`, `go vet ./...`, `go test ./...`; root-context Docker build | gRPC `ListProducts` returned 10 products. |
| Payment | Root-context Docker build; `npm ci --omit=dev` | gRPC `Charge` returned a transaction ID using the local flagd fixture. The existing npm lockfile reports 59 audit findings (50 moderate, 8 high, 1 critical); dependency remediation is outside this CI/CD change. |
| Currency | Root-context Docker build with `OPENTELEMETRY_CPP_VERSION=1.23.0` | gRPC `Convert` returned EUR for a USD request. |
| Email | Root-context Docker build; `ruby -c src/email/email_server.rb` | HTTP `/health` returned `ok`; a confirmation POST completed and the local test mail adapter logged the recipient. |
| Shipping | Root-context Docker build (including `cargo test --locked --features=dockerproto`) | gRPC `GetQuote` returned the configured USD quote from a local HTTP fixture. |

### Reproduce and verify

Use the upstream Docker instructions below to get a local baseline. For an EKS deployment, review the infrastructure plan and image references first, connect `kubectl` to your own EKS cluster, then apply the manifests for the intended namespace. Use `kubectl get pods,svc -n <namespace>` to inspect workloads and services; use `kubectl rollout status deployment/<name> -n <namespace>` to verify the deployment, then smoke-test the storefront. AWS resources can incur charges.

---

**Note:** This project is a fork of `opentelemetry-demo`. Thanks to the team and contributors for opensourcing this wonderful demo project. Definitely one of the best on internet.

<!-- markdownlint-disable-next-line -->
# <img src="https://opentelemetry.io/img/logos/opentelemetry-logo-nav.png" alt="OTel logo" width="45"> OpenTelemetry Demo

[![Slack](https://img.shields.io/badge/slack-@cncf/otel/demo-brightgreen.svg?logo=slack)](https://cloud-native.slack.com/archives/C03B4CWV4DA)
[![Version](https://img.shields.io/github/v/release/open-telemetry/opentelemetry-demo?color=blueviolet)](https://github.com/open-telemetry/opentelemetry-demo/releases)
[![Commits](https://img.shields.io/github/commits-since/open-telemetry/opentelemetry-demo/latest?color=ff69b4&include_prereleases)](https://github.com/open-telemetry/opentelemetry-demo/graphs/commit-activity)
[![Downloads](https://img.shields.io/docker/pulls/otel/demo)](https://hub.docker.com/r/otel/demo)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg?color=red)](https://github.com/open-telemetry/opentelemetry-demo/blob/main/LICENSE)
[![Integration Tests](https://github.com/open-telemetry/opentelemetry-demo/actions/workflows/run-integration-tests.yml/badge.svg)](https://github.com/open-telemetry/opentelemetry-demo/actions/workflows/run-integration-tests.yml)
[![Artifact Hub](https://img.shields.io/endpoint?url=https://artifacthub.io/badge/repository/opentelemetry-demo)](https://artifacthub.io/packages/helm/opentelemetry-helm/opentelemetry-demo)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/9247/badge)](https://www.bestpractices.dev/en/projects/9247)

## Welcome to the OpenTelemetry Astronomy Shop Demo

This repository contains the OpenTelemetry Astronomy Shop, a microservice-based
distributed system intended to illustrate the implementation of OpenTelemetry in
a near real-world environment.

Our goals are threefold:

- Provide a realistic example of a distributed system that can be used to
  demonstrate OpenTelemetry instrumentation and observability.
- Build a base for vendors, tooling authors, and others to extend and
  demonstrate their OpenTelemetry integrations.
- Create a living example for OpenTelemetry contributors to use for testing new
  versions of the API, SDK, and other components or enhancements.

We've already made [huge
progress](https://github.com/open-telemetry/opentelemetry-demo/blob/main/CHANGELOG.md),
and development is ongoing. We hope to represent the full feature set of
OpenTelemetry across its languages in the future.

If you'd like to help (**which we would love**), check out our [contributing
guidance](./CONTRIBUTING.md).

If you'd like to extend this demo or maintain a fork of it, read our
[fork guidance](https://opentelemetry.io/docs/demo/forking/).

## Quick start

You can be up and running with the demo in a few minutes. Check out the docs for
your preferred deployment method:

- [Docker](https://opentelemetry.io/docs/demo/docker_deployment/)
- [Kubernetes](https://opentelemetry.io/docs/demo/kubernetes_deployment/)

## Documentation

For detailed documentation, see [Demo Documentation][docs]. If you're curious
about a specific feature, the [docs landing page][docs] can point you in the
right direction.

## Demos featuring the Astronomy Shop

We welcome any vendor to fork the project to demonstrate their services and
adding a link below. The community is committed to maintaining the project and
keeping it up to date for you.

|                           |                |                                  |
|---------------------------|----------------|----------------------------------|
| [AlibabaCloud LogService] | [Elastic]      | [OpenSearch]                     |
| [AppDynamics]             | [Google Cloud] | [Sentry]                         |
| [Aspecto]                 | [Grafana Labs] | [ServiceNow Cloud Observability] |
| [Axiom]                   | [Guance]       | [Splunk]                         |
| [Axoflow]                 | [Honeycomb.io] | [Sumo Logic]                     |
| [Azure Data Explorer]     | [Instana]      | [TelemetryHub]                   |
| [Coralogix]               | [Kloudfuse]    | [Teletrace]                      |
| [Dash0]                   | [Liatrio]      | [Tracetest]                      |
| [Datadog]                 | [Logz.io]      | [Uptrace]                        |
| [Dynatrace]               | [New Relic]    |                                  |

## Contributing

To get involved with the project see our [CONTRIBUTING](CONTRIBUTING.md)
documentation. Our [SIG Calls](CONTRIBUTING.md#join-a-sig-call) are every other
Monday at 8:30 AM PST and anyone is welcome.

## Project leadership

[Maintainers](https://github.com/open-telemetry/community/blob/main/guides/contributor/membership.md#maintainer)
([@open-telemetry/demo-maintainers](https://github.com/orgs/open-telemetry/teams/demo-maintainers)):

- [Juliano Costa](https://github.com/julianocosta89), Datadog
- [Mikko Viitanen](https://github.com/mviitane), Dynatrace
- [Pierre Tessier](https://github.com/puckpuck), Honeycomb

[Approvers](https://github.com/open-telemetry/community/blob/main/guides/contributor/membership.md#approver)
([@open-telemetry/demo-approvers](https://github.com/orgs/open-telemetry/teams/demo-approvers)):

- [Cedric Ziel](https://github.com/cedricziel) Grafana Labs
- [Penghan Wang](https://github.com/wph95), AppDynamics
- [Reiley Yang](https://github.com/reyang), Microsoft
- [Roger Coll](https://github.com/rogercoll), Elastic
- [Ziqi Zhao](https://github.com/fatsheep9146), Alibaba

Emeritus:

- [Austin Parker](https://github.com/austinlparker)
- [Carter Socha](https://github.com/cartersocha)
- [Michael Maxwell](https://github.com/mic-max)
- [Morgan McLean](https://github.com/mtwo)

### Thanks to all the people who have contributed

[![contributors](https://contributors-img.web.app/image?repo=open-telemetry/opentelemetry-demo)](https://github.com/open-telemetry/opentelemetry-demo/graphs/contributors)

[docs]: https://opentelemetry.io/docs/demo/

<!-- Links for Demos featuring the Astronomy Shop section -->

[AlibabaCloud LogService]: https://github.com/aliyun-sls/opentelemetry-demo
[AppDynamics]: https://www.appdynamics.com/blog/cloud/how-to-observe-opentelemetry-demo-app-in-appdynamics-cloud/
[Aspecto]: https://github.com/aspecto-io/opentelemetry-demo
[Axiom]: https://play.axiom.co/axiom-play-qf1k/dashboards/otel.traces.otel-demo-traces
[Axoflow]: https://axoflow.com/opentelemetry-support-in-more-detail-in-axosyslog-and-syslog-ng/
[Azure Data Explorer]: https://github.com/Azure/Azure-kusto-opentelemetry-demo
[Coralogix]: https://coralogix.com/blog/configure-otel-demo-send-telemetry-data-coralogix
[Dash0]: https://github.com/dash0hq/opentelemetry-demo
[Datadog]: https://docs.datadoghq.com/opentelemetry/guide/otel_demo_to_datadog
[Dynatrace]: https://www.dynatrace.com/news/blog/opentelemetry-demo-application-with-dynatrace/
[Elastic]: https://github.com/elastic/opentelemetry-demo
[Google Cloud]: https://github.com/GoogleCloudPlatform/opentelemetry-demo
[Grafana Labs]: https://github.com/grafana/opentelemetry-demo
[Guance]: https://github.com/GuanceCloud/opentelemetry-demo
[Honeycomb.io]: https://github.com/honeycombio/opentelemetry-demo
[Instana]: https://github.com/instana/opentelemetry-demo
[Kloudfuse]: https://github.com/kloudfuse/opentelemetry-demo
[Liatrio]: https://github.com/liatrio/opentelemetry-demo
[Logz.io]: https://logz.io/learn/how-to-run-opentelemetry-demo-with-logz-io/
[New Relic]: https://github.com/newrelic/opentelemetry-demo
[OpenSearch]: https://github.com/opensearch-project/opentelemetry-demo
[Sentry]: https://github.com/getsentry/opentelemetry-demo
[ServiceNow Cloud Observability]: https://docs.lightstep.com/otel/quick-start-operator#send-data-from-the-opentelemetry-demo
[Splunk]: https://github.com/signalfx/opentelemetry-demo
[Sumo Logic]: https://www.sumologic.com/blog/common-opentelemetry-demo-application/
[TelemetryHub]: https://github.com/TelemetryHub/opentelemetry-demo/tree/telemetryhub-backend
[Teletrace]: https://github.com/teletrace/opentelemetry-demo
[Tracetest]: https://github.com/kubeshop/opentelemetry-demo
[Uptrace]: https://github.com/uptrace/uptrace/tree/master/example/opentelemetry-demo
