# Microsoft Dataverse

## Sync overview

The Microsoft Dataverse source connector syncs data from a [Microsoft Dataverse](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/overview) environment using the [Dataverse Web API](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/overview) (v9.2).

### Output schema

The connector automatically discovers all entities in your Dataverse instance using the [EntityDefinitions](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/reference/entitymetadata) metadata API. Each entity becomes a stream. The connector uses `$select` projection during discovery to retrieve only the metadata fields it needs, keeping the response small even for large instances.

### Data type mapping

| Integration Type      | Airbyte Type              | Notes                                    |
| :-------------------- | :------------------------ | :--------------------------------------- |
| `String`              | `string`                  |                                          |
| `UniqueIdentifier`    | `string`                  |                                          |
| `DateTime` (DateOnly) | `date`                    | Fields with `DateTimeBehavior=DateOnly`  |
| `DateTime` (other)    | `timestamp with timezone` | `UserLocal` and `TimeZoneIndependent`    |
| `Integer`             | `integer`                 |                                          |
| `BigInt`              | `integer`                 |                                          |
| `Money`               | `number`                  |                                          |
| `Boolean`             | `boolean`                 |                                          |
| `Double`              | `number`                  |                                          |
| `Decimal`             | `number`                  |                                          |
| `Picklist`            | `integer`                 | Option set numeric value                 |
| `Lookup`              | `string`                  | Exposed as `_<name>_value` GUID columns  |
| `Status`              | `integer`                 |                                          |
| `State`               | `integer`                 |                                          |
| `Virtual`             | _(skipped)_               | Virtual fields are not synced            |

Any type not listed above is mapped to `string`.

### Features

| Feature                       | Supported? | Notes                                                                                                                                                                               |
| :---------------------------- | :--------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Full Refresh Sync             | Yes        |                                                                                                                                                                                     |
| Incremental Sync              | Yes        | Uses [Dataverse change tracking](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/use-change-tracking-synchronize-data-external-systems) with OData delta links |
| Replicate Incremental Deletes | Yes        | Deleted records are emitted with only the primary key; all other fields are null                                                                                                     |
| SSL connection                | Yes        |                                                                                                                                                                                     |
| Namespaces                    | No         |                                                                                                                                                                                     |

Incremental sync relies on [change tracking](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/use-change-tracking-synchronize-data-external-systems). Only entities that have change tracking enabled appear as incremental streams. Entities without change tracking support full refresh only. You can enable change tracking on a table in the [Power Apps maker portal](https://make.powerapps.com) under **Tables > Properties > Advanced options > Track changes**.

## Getting started

### Requirements

- A Microsoft Dataverse environment URL (for example, `https://yourorg.crm.dynamics.com`)
- An [app registration](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/walkthrough-register-app-azure-active-directory) in Microsoft Entra ID with a client secret
- An [application user](https://learn.microsoft.com/en-us/power-platform/admin/manage-application-users) in your Dataverse environment assigned a security role with read access to the tables you want to sync

### Setup guide

This connector authenticates using the OAuth 2.0 `client_credentials` flow. You need to register an application in Microsoft Entra ID and create an application user in your Dataverse environment.

1. **Register an app in Microsoft Entra ID.** Follow the [Microsoft tutorial](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/walkthrough-register-app-azure-active-directory) to register a new application. Under **Certificates & secrets**, create a client secret and note the secret value.
2. **Create an application user in Dataverse.** In the [Power Platform admin center](https://admin.powerplatform.microsoft.com), open your environment, go to **Settings > Users + permissions > Application users**, and add your app registration's client ID. Assign a security role that grants read access to the tables you want to replicate (for example, a custom role or the built-in **Service Reader** role).
3. **Configure the connector in Airbyte.** Enter the following values:
   - **URL**: Your Dataverse environment URL (for example, `https://yourorg.crm.dynamics.com`). Do not include a trailing slash or path.
   - **Tenant ID**: The directory (tenant) ID from your app registration's **Overview** page in the Azure portal.
   - **Client ID**: The application (client) ID from your app registration.
   - **Client Secret**: The client secret value you created in step 1.
   - **Max page size** _(optional)_: The maximum number of records per API response page. Defaults to 5000. Reduce this if you encounter timeouts on tables with wide rows.

For more details about Dataverse OAuth authentication, see [Use OAuth with Dataverse](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/authenticate-oauth).

## IP allow list

If you use Airbyte Cloud and your organization restricts access to specific IPs, add the [Airbyte Cloud IP addresses](https://docs.airbyte.com/platform/operating-airbyte/ip-allowlist) to your allow list.

## Changelog

<details>
  <summary>Expand to review</summary>

| Version | Date       | Pull Request                                             | Subject                                                                                |
| :------ | :--------- | :------------------------------------------------------- | :------------------------------------------------------------------------------------- |
| 1.0.1 | 2026-06-02 | [78805](https://github.com/airbytehq/airbyte/pull/78805) | Update dependencies |
| 1.0.0 | 2026-05-13 | [77565](https://github.com/airbytehq/airbyte/pull/77565) | Map DateOnly fields to `date` format instead of `date-time`. Add `$select` projection to discovery to reduce metadata payload size. Streams with DateOnly fields require a schema refresh and data reset. |
| 0.1.32 | 2025-05-10 | [60052](https://github.com/airbytehq/airbyte/pull/60052) | Update dependencies |
| 0.1.31 | 2025-05-03 | [59292](https://github.com/airbytehq/airbyte/pull/59292) | Update dependencies |
| 0.1.30 | 2025-04-26 | [58830](https://github.com/airbytehq/airbyte/pull/58830) | Update dependencies |
| 0.1.29 | 2025-04-19 | [57684](https://github.com/airbytehq/airbyte/pull/57684) | Update dependencies |
| 0.1.28 | 2025-04-05 | [57100](https://github.com/airbytehq/airbyte/pull/57100) | Update dependencies |
| 0.1.27 | 2025-03-29 | [56631](https://github.com/airbytehq/airbyte/pull/56631) | Update dependencies |
| 0.1.26 | 2025-03-22 | [56043](https://github.com/airbytehq/airbyte/pull/56043) | Update dependencies |
| 0.1.25 | 2025-03-08 | [55454](https://github.com/airbytehq/airbyte/pull/55454) | Update dependencies |
| 0.1.24 | 2025-03-01 | [54768](https://github.com/airbytehq/airbyte/pull/54768) | Update dependencies |
| 0.1.23 | 2025-02-22 | [54356](https://github.com/airbytehq/airbyte/pull/54356) | Update dependencies |
| 0.1.22 | 2025-02-15 | [46493](https://github.com/airbytehq/airbyte/pull/46493) | Update dependencies |
| 0.1.21 | 2024-09-26 | [ ](https://github.com/airbytehq/airbyte/pull/ ) | Make Dataverse available on Airbyte Cloud |
| 0.1.20 | 2024-09-21 | [45777](https://github.com/airbytehq/airbyte/pull/45777) | Update dependencies |
| 0.1.19 | 2024-09-14 | [45482](https://github.com/airbytehq/airbyte/pull/45482) | Update dependencies |
| 0.1.18 | 2024-09-07 | [45224](https://github.com/airbytehq/airbyte/pull/45224) | Update dependencies |
| 0.1.17 | 2024-08-31 | [44987](https://github.com/airbytehq/airbyte/pull/44987) | Update dependencies |
| 0.1.16 | 2024-08-24 | [44640](https://github.com/airbytehq/airbyte/pull/44640) | Update dependencies |
| 0.1.15 | 2024-08-17 | [44224](https://github.com/airbytehq/airbyte/pull/44224) | Update dependencies |
| 0.1.14 | 2024-08-10 | [43653](https://github.com/airbytehq/airbyte/pull/43653) | Update dependencies |
| 0.1.13 | 2024-08-03 | [43164](https://github.com/airbytehq/airbyte/pull/43164) | Update dependencies |
| 0.1.12 | 2024-07-27 | [42612](https://github.com/airbytehq/airbyte/pull/42612) | Update dependencies |
| 0.1.11 | 2024-07-20 | [42373](https://github.com/airbytehq/airbyte/pull/42373) | Update dependencies |
| 0.1.10 | 2024-07-13 | [41920](https://github.com/airbytehq/airbyte/pull/41920) | Update dependencies |
| 0.1.9 | 2024-07-10 | [41346](https://github.com/airbytehq/airbyte/pull/41346) | Update dependencies |
| 0.1.8 | 2024-07-09 | [41247](https://github.com/airbytehq/airbyte/pull/41247) | Update dependencies |
| 0.1.7 | 2024-07-06 | [40800](https://github.com/airbytehq/airbyte/pull/40800) | Update dependencies |
| 0.1.6 | 2024-06-25 | [40340](https://github.com/airbytehq/airbyte/pull/40340) | Update dependencies |
| 0.1.5 | 2024-06-21 | [39931](https://github.com/airbytehq/airbyte/pull/39931) | Update dependencies |
| 0.1.4 | 2024-06-06 | [39265](https://github.com/airbytehq/airbyte/pull/39265) | [autopull] Upgrade base image to v1.2.2 |
| 0.1.3 | 2024-05-20 | [38397](https://github.com/airbytehq/airbyte/pull/38397) | [autopull] base image + poetry + up_to_date |
| 0.1.2 | 2023-08-24 | [29732](https://github.com/airbytehq/airbyte/pull/29732) | 🐛 Source Microsoft Dataverse: Adjust source_default_cursor when modifiedon not exists |
| 0.1.1 | 2023-03-16 | [22805](https://github.com/airbytehq/airbyte/pull/22805) | Fixed deduped cursor field value update |
| 0.1.0 | 2022-11-14 | [18646](https://github.com/airbytehq/airbyte/pull/18646) | 🎉 New Source: Microsoft Dataverse [python cdk] |

</details>
