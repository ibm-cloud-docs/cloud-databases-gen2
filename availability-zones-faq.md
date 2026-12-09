---
copyright:
  years: 2026
lastupdated: "2026-12-09"

subcollection: cloud-databases-gen2

keywords: data center, multizone regions, cloud status, viewing cloud status, incident

---

{{site.data.keyword.attribute-definition-list}}

# Availability zones FAQ for Gen 2 {{site.data.keyword.databases-for}}
{: #faq-availability-zones}
{: faq}
{: support}

[Gen 2]{: tag-purple}


Find answers about availability zones and the multizone and single-zone regions where you can create Gen 2 {{site.data.keyword.databases-for}} instances on {{site.data.keyword.cloud}}.
{: shortdesc}

You can create a {{site.data.keyword.databases-for}} instance on {{site.data.keyword.cloud_notm}} in a multizone or single-zone region. To provision an instance in a region, see the provisioning documentation for your database service:

- Provisioning [{{site.data.keyword.databases-for-postgresql}}](/docs/databases-for-postgresql-gen2?topic=databases-for-postgresql-gen2-provisioning){: external}
- Provisioning [{{site.data.keyword.databases-for-mongodb}}](/docs/databases-for-mongodb-gen2?topic=databases-for-mongodb-gen2-provisioning){: external}
- Provisioning [{{site.data.keyword.databases-for-redis}} ](/docs/databases-for-redis-gen2?topic=databases-for-redis-gen2-provisioning){: external}
- Provisioning [{{site.data.keyword.databases-for-elasticsearch}} Standard and Enterprise](/docs/databases-for-elasticsearch-gen2?topic=databases-for-elasticsearch-gen2-provisioning){: external}
- Provisioning [{{site.data.keyword.databases-for-mysql}}](/docs/databases-for-mysql-gen2?topic=databases-for-mysql-gen2-provisioning){: external}
- Provisioning [{{site.data.keyword.messages-for-rabbitmq}}](/docs/messages-for-rabbitmq-gen2?topic=messages-for-rabbitmq-gen2-provisioning){: external}

## What is an availability zone?
{: #what-availability-zone}
{: faq}

An availability zone is a data center within an {{site.data.keyword.cloud_notm}} multizone region. {{site.data.keyword.cloud_notm}} has a resilient global network of locations to host your highly available cloud workload. You can create resources in different locations, such as a region or data center, but with the same billing and usage view. You can also deploy your apps to the location that is nearest to your customers to achieve low application latency. {{site.data.keyword.cloud_notm}} provides three tiers of regions: [multizone regions](#x9774820){: term}, [single-campus multizone regions](#x10127487){: term}, and [data centers](#x2439906){: term}.

For more information about {{site.data.keyword.cloud_notm}} locations, see [Region and data center locations for resource deployment](/docs/overview?topic=overview-locations).
