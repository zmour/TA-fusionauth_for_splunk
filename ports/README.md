# FusionAuth: Microsoft Sentinel, Google SecOps and Elastic

The same data source as the Splunk add-on of this repository, for three other platforms.

| Platform | What is here |
|---|---|
| Microsoft Sentinel | `sentinel/Solutions/FusionAuth`: CCF connector, 2 parser(s), 2 analytic rules, 1 hunting query |
| Google SecOps | `google-secops/fusionauth`: response integration (Ping, Search Login Records, Search Audit Log) |
| Elastic | [`fusionauth`](https://github.com/zmour/integrations/tree/add-fusionauth-integration/packages/fusionauth) |

**Not tested on a real FusionAuth account, Sentinel workspace or SecOps instance yet.** The checks below ran offline.

## What became of the Splunk add-on

| Splunk | Microsoft Sentinel |
|---|---|
| Input and source type `fusionauth:audit` | Table `FusionAuth_Audit_CL`, filled by the CCF connector |
| Input and source type `fusionauth:login` | Table `FusionAuth_Login_CL`, filled by the CCF connector |
| CIM mapping (Change, Authentication) | Parsers `FusionAuthAuditEvent`, `FusionAuthAuthentication`, with ASIM-style field names |
| Encrypted account | Secure parameters of the connector |
| Proxy, log level | Dropped: the collection runs in Azure |
| Position in the KV store | Dropped: Sentinel keeps the time window |

Detections are new, the add-on had none:

- **Many accounts signed in from one IP address** (Medium): At least 10 different accounts signed in from the same address in one hour. This is typical of credential stuffing that worked. Add the addresses of your offices and proxies to the exclusion list.
- **Account signed in from three countries** (Medium): The same account signed in from at least three countries in one day.

## Checks

| Check | Result |
|---|---|
| Azure-Sentinel local validation (39 checks or more) | no failure; the .NET tests were skipped, no .NET here |
| KQL of the transforms, parsers, rules and hunting queries, with the Kusto language service | no error |
| ARM-TTK, run by the V3.1 packager | 50 passed, 0 failed |
| Google `mp validate` | 23 of 23 |
| Google `mp test`, with a simulated API (429, paging, wrong credentials) | all passed |
| Elastic package: pipelines, CEL program against a simulated API, package-spec | all passed; `elastic-package test` not run |

The packager looks up the Microsoft catalogue, which was not reachable. A new solution has no entry there, so the lookup was answered with an empty list.

## Limits

- The FusionAuth instance must be reachable from the cloud over HTTPS. For an instance on a private network keep the Splunk add-on or the Elastic Agent.
- Login records are treated as successful sign-ins, as in the Splunk add-on.

## Send upstream

1. **Sentinel**: copy `sentinel/` over a fork of Azure/Azure-Sentinel, add `FusionAuthCCF` to `.script/tests/detectionTemplateSchemaValidation/ValidConnectorIds.json`, open the pull request. `publisherId` in `SolutionMetadata.json` must be the one of your Partner Center account.
2. **Google**: copy `google-secops/fusionauth` to `content/response_integrations/third_party/community/` in a fork of chronicle/content-hub, sign the Google CLA, open the pull request.

FusionAuth is a trademark of its owner. These ports are not affiliated with or endorsed by FusionAuth, Microsoft, Google or Elastic.

Author: Ali Zemour (ali.zemour@gmail.com)
