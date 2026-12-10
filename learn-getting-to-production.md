---
copyright:
  years: 2026
lastupdated: "2026-12-09"

keywords: guidance, recommendations, best practices, initial steps, setup

subcollection: cloud-databases-gen2

---

{{site.data.keyword.attribute-definition-list}}

# Getting to production with Gen 2 {{site.data.keyword.databases-for}}
{: #getting-to-production}

[Gen 2]{: tag-purple}


Use a checklist to prepare your Gen 2 {{site.data.keyword.databases-for}} instance on {{site.data.keyword.cloud_notm}} for production, from data modeling and encryption keys to notifications.
{: shortdesc}

## Prework
{: #before-starting}

- [ ] To ensure cloud-native alignment, complete your data modeling and architectural reviews. For help with data modeling and architecture, contact the [IBM Garage](https://www.ibm.com/garage){: external}.
- [ ] Determine the best method for your initial setup, including [Terraform, API, CLI, or UI methods](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-gen2-offerings).
- [ ] Determine the [compute profile](/docs/cloud-databases?topic=cloud-databases-hosting-models&interface=ui), selecting from available isolated configurations that define performance characteristics and resource allocation.
- [ ] To manage your database's encryption key for data-at-rest, you must [Bring your own encryption key (BYOK)](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-key-protect) when creating your database. This setup cannot be changed after your instance is provisioned.
- [ ] Make sure that [IAM access policies and resource groups](/docs/iam?topic=iam-access-getstarted) are set up correctly for your business protocols.
- [ ] Understand your database's high availability model. This is covered in the "High-Availability" section of each database's documentation.
- [ ] To ensure you receive messages, enroll in [IBM Cloud notifications](/docs/support?topic=support-email-prefs){: external}, specifically the "Resource Activity" notification. {{site.data.keyword.IBM_notm}} notifies you when your database version is approaching end of life. In addition, you can bookmark the [Database version lifecycle policy](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-versioning-policy), which is kept up to date with end of life dates and resources for all databases.


## Sample getting-to-production checklist
{: #sample-checklist}

- [ ] Create a database with the required compute profile and disk. Gen 2 instances are only available with Isolated Compute, which provides hypervisor level isolation with guaranteed vCPU and RAM.
- [ ] While these scaling parameters can be changed after the initial provisioning, disks cannot be scaled down.
- [ ] Add users. See the related documentation for your {{site.data.keyword.databases-for}} instance.
- [ ] Create the `manager` service-credential. You can rotate the `manager` service-credential passwords either directly in the database or by using the user management API.
- [ ] Set up monitoring with {{site.data.keyword.monitoringfull}}, {{site.data.keyword.atracker_full}}, and {{site.data.keyword.logs_full}}. At minimum, set alerts on:
   * [{{site.data.keyword.monitoringlong_notm}}](/docs/monitoring) - when disk usage is greater than 80% of provisioned capacity. We also encourage you to use, understand, and alert on all provided metrics, such as disk I/O or CPU usage. 
   * [{{site.data.keyword.atracker_full_notm}}](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-at_events) audit events for control plane actions, such as failed backups, IP allowlist updates, and auto scaling.
   * [{{site.data.keyword.logs_full_notm}}](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-logging) - any particular database-specific logs you want to be notified about, such as slow query logs.
   * If available, turn on granular in-database auditing (only available for {{site.data.keyword.databases-for-postgresql}} and {{site.data.keyword.databases-for-mongodb}} Enterprise Edition).


- [ ] Make sure that your application uses TLS for connecting to the database. Insecure connections to {{site.data.keyword.databases-for}} are not supported.
- [ ] Thoroughly load test, and then load test again.
- [ ] Validate the application's reconnect logic. For some applications retry is not enough and you must reconnect. Review the article, [Unresponsive Redis Service](https://developer.ibm.com/articles/error-detection-and-handling-with-redis/){: external} for an example of implementation on {{site.data.keyword.databases-for-redis_full}}.
- [ ] Set up development and testing environments as separate instances, then work through this checklist again.
- [ ] Complete [Disaster recovery](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-ha-dr) testing. Test restoring your application to a different IBM Cloud region. Ensure you are able to connect to a "restored" database with new connection details.
    * Understand your Recovery Point Objective (RPO) and Recovery Time Objective (RTO) requirements and ensure that you can meet them with your database's configuration.

To resolve a database's UUID, use the command `ibmcloud resource search UUID`. Other useful CLI commands are: `ibmcloud cdb about` and `ibmcloud cdb cxn`. For more information, see the [CLI plug-in reference documentation](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-cdb-reference).
{: tip}
