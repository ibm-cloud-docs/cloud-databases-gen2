---
copyright:
  years: 2026
lastupdated: "2026-12-09"

subcollection: cloud-databases-gen2

keywords: migrating cloud-databases, data center cloud-databases

---

{{site.data.keyword.attribute-definition-list}}

# Migrating resources to a different data center
{: #migrate-data-center}

[Gen 2]{: tag-purple}

Learn how to migrate your {{site.data.keyword.databases-for}} resources when {{site.data.keyword.cloud_notm}} closes older data centers and opens newer data centers and multizone regions.
{: shortdesc}

{{site.data.keyword.cloud}}'s investments in data center infrastructure include rolling out newer data centers and multizone regions (MZRs) and closing older data centers that are unsuitable for upgrading.

For a current list of data centers, see [Location for resource deployment](/docs/overview?topic=overview-locations){: external}.

For information on data center closures, see [Data center migrations](/docs/account?topic=account-migrate-data-center){: external}.

## Migrating your resources
{: #migrating-your-resources}

To identify affected resources, explore available offers, or review recommended configurations, contact the {{site.data.keyword.IBM_notm}} 24x7 Client Success team through [Live chat](https://www.ibm.com/solutions/cloud-data-centers){: external}.

To avoid any disruption to your service, please complete the following steps to migrate your resources from your current data center to your new location:

- Restore your backup into a new database, in a new region. For more information, see [Managing Cloud Databases backups](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-dashboard-backups&interface=ui){: external}.
- For an {{site.data.keyword.databases-for-postgresql_full}} deployment, you can deploy [Read Replicas](/docs/databases-for-postgresql?topic=databases-for-postgresql-read-only-replicas){: external} into a new region and turn that Read Replica into a stand-alone database.
