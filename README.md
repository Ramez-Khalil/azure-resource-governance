# Azure Resource Governance Dashboard

I used Azure Resource Graph to check a web app and its App Service plan against an allowed-region list and a tagging convention. I pinned the query to a private Azure dashboard so I could repeat the audit without opening each resource.

![Azure dashboard showing two westus3 resources with allowed region matches and missing Purpose tags](region-tag-audit.jpg)

On December 14, 2026, I rechecked the web app and its App Service plan. Both ran in an allowed region (`westus3`), and both were missing the resource-level `Purpose` tag.

## How the audit works

```mermaid
flowchart LR
  A[Azure Resource Graph] --> B[Filter by subscription and resource group]
  B --> C[Check region and Purpose tag]
  B --> D[Count resources by type]
  C --> E[Private dashboard table]
  D --> F[Resource Graph Explorer bar chart]
```

- The [region and tag query](queries/region-and-tag-audit.kql) compares each location with the allowed list and checks whether `tags.Purpose` is empty. It returns a row per resource so I can see which check failed.
- The [resource count query](queries/resource-counts.kql) groups the same inventory by resource type. I used the bar chart in Resource Graph Explorer to check the scope of the audit.

## Verified results
Verified in the Azure portal on November 15, 2026:

| Check | Result |
| --- | --- |
| Inventory | 2 resources: one App Service plan and one web app |
| Region | Both resources in westus3 |
| Region comparison | Both match the explicitly configured allowed-region list |
| Purpose tag coverage | Both resources lack a resource-level Purpose tag |
| Dashboard | Region and tag audit tile rendered live results |
| Count visualization | Bar chart showed one resource of each type |

The query checks tags on each resource. A missing `Purpose` value flags an item for review. The results describe the rules in these queries and do not establish Azure Policy compliance.

## Reproduce the audit

1. Open Resource Graph Explorer in the Azure portal with read access to the resources you want to inspect.
2. In both queries, replace `YOUR_SUBSCRIPTION_ID` and `rg-identity-lab` with your subscription ID and resource group. Adjust the allowed regions in the audit query.
3. Run both queries and save them as private queries. Compare the total count with the number of audit rows.
4. Pin the audit table to a private dashboard. In Explorer, select **Charts** for the count query and choose a bar chart.

The [sanitized dashboard export](dashboard.template.json) contains its own copy of the audit query. Apply the same scope and region changes there before using the portal’s **Upload** option. I verified the pinned dashboard in the portal. Uploading the sanitized template remains untested.

## References
- [Azure Resource Graph overview](https://learn.microsoft.com/en-us/azure/governance/resource-graph/overview)
- [Run a query in the Azure portal](https://learn.microsoft.com/en-us/azure/governance/resource-graph/first-query-portal)
- [Create and share queries](https://learn.microsoft.com/en-us/azure/governance/resource-graph/tutorials/create-share-query)
