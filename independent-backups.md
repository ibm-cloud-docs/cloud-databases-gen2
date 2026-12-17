---

copyright:
  years: 2026
lastupdated: "2026-12-17"

subcollection: cloud-databases-gen2

keywords: independent backups, decoupled backups, backup lifecycle, backup management, cross-region backups, mysql backups

---

{{site.data.keyword.attribute-definition-list}}

# Managing independent backups for Gen 2 {{site.data.keyword.databases-for}}
{: #independent-backups}

[Gen 2]{: tag-purple}

Independent backups are currently available only for {{site.data.keyword.databases-for-postgresql}}, {{site.data.keyword.databases-for-mongodb}}, {{site.data.keyword.databases-for-redis}}, {{site.data.keyword.databases-for-elasticsearch}},  and {{site.data.keyword.databases-for-mysql}}.
{: important}

Understand independent backups, which are separate service instances that keep your Gen 2 {{site.data.keyword.databases-for}} backup data after the source database is deleted.
{: shortdesc}

Independent backups represent a fundamental shift in how {{site.data.keyword.databases-for}} Gen 2 manages backup data. Unlike traditional backups that are tightly coupled to your database instance lifecycle, independent backups exist as separate, provisionable service instances with their own lifecycle. You can retain backup data even after you delete the source database instance. Independent backups are billed as separate service instances. For more information, see [Independent backups billing](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-pricing#pricing-independent-backups-billing).

## What are independent backups?
{: #what-are-independent-backups}

Independent backups are backup instances that operate independently from your database service instances. Each independent backup is a fully managed service resource with its own:

- Service name and Cloud Resource Name (CRN)
- Lifecycle management through {{site.data.keyword.cloud_notm}} Resource Controller
- Billing and resource tracking
- Access control and permissions

This architecture provides greater flexibility in managing your backup data, enabling use cases such as long-term data retention, compliance requirements, and disaster recovery scenarios where the source database no longer exists.

## Key differences from coupled backups
{: #independent-vs-coupled}

| Feature | Coupled backups | Independent backups |
|---------|-------------------------|---------------------|
| Lifecycle | Tied to database instance | Independent of database instance |
| Persistence | Deleted when instance deleted | Can be persisted after instance deletion |
| Management | UI only | {{site.data.keyword.cloud_notm}} Resource Controller |
| Visibility | Instance UI only | Database Hub, Resource List, Instance UI |
| Deletion | Automatic only (30 days) | Manual and automatic |
| Cross-region copies | Not supported | PostgreSQL only |
| Provisioning | Automatic and on-demand | Automatic and on-demand |
| Billing | Included with instance | Separate service billing |
{: caption="Comparison of coupled and independent backups" caption-side="bottom"}

## How independent backups work
{: #how-independent-backups-work}

### Automatic backup creation
{: #automatic-backup-creation}

When you provision a Gen 2 {{site.data.keyword.databases-for}} instance, the service automatically creates independent backup instances for your scheduled daily backups. These backups:

- Are created daily according to your backup schedule
- Are retained for 30 days by default and can be configured from 7 days to 60 days
- Are managed automatically by the service
- Appear in your Resource List and Database Hub

### On-demand backup creation
{: #ondemand-backup-creation}

You can create on-demand independent backups at any time by using the {{site.data.keyword.cloud_notm}} Resource Controller. These backups:

- Are created immediately upon request
- Follow the same retention policies as automatic backups
- Can be deleted manually before they expire
- Are useful before major changes or migrations

### Backup lifecycle
{: #backup-lifecycle}

Independent backups follow this lifecycle:

1. **Provisioning**: The backup instance is created automatically or on demand.
2. **Active**: The backup is available for restore operations.
3. **Expiration**: The backup reaches end of its retention period (30 days by default and configurable up to 60 days).
4. **Deletion**: The backup is automatically deleted at expiration or can be deleted manually before it expires.

Unlike coupled backups, independent backups can be manually deleted at any time through the Resource Controller, giving you greater control over your backup data and associated costs.

## Prerequisites
{: #backup-prerequisites}

Before you use independent backups, ensure that service-to-service authorization is configured for the following operations:

- Provisioning a database instance
- Updating a database instance
- Deprovisioning a database instance that is configured with preserve: false
- Provisioning independent backups

When a database instance is configured with preserve: false, its independent backups are also deleted when the database instance is permanently deleted.

For more information, see [Service-to-service authorization](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-iam&interface=ui#s2s-authorization-backups).

## Accessing your backups
{: #accessing-backups}

You can access independent backups in multiple locations:

Instance UI
:   Go to your database instance's Dashboard and see the **Backups and restore** tab.

Database Hub
:   View all backups across your account in a centralized location.

Resource List
:   Independent backups appear as separate service instances.

Gen 2 {{site.data.keyword.databases-for}} backups can only be restored within the same region where they were created.
{: note}

## Viewing independent backups
{: #viewing-independent-backups}

Independent backups can be viewed in multiple locations:

### Database Hub
{: #database-hub-view}
{: ui}

The {{site.data.keyword.cloud_notm}} console provides a centralized view of all backups across your account:

1. Navigate to the {{site.data.keyword.cloud_notm}} console and go to **Resource list** > **Databases**.
2. View your database instances and their associated backups.
3. Independent backups appear as separate service instances in your resource list.

This helps you identify backups that might need cleanup or long-term retention.

### Resource list
{: #resource-list-view}
{: ui}

Independent backups appear as separate service instances in your {{site.data.keyword.cloud_notm}} Resource List:

1. Navigate to your [Resource List](https://cloud.ibm.com/resources){: external}.
2. Filter by service type to show backup instances.
3. Click a backup instance to view details and manage its lifecycle.

### Instance backups and Restore tab
{: #instance-view}
{: ui}

In the UI, navigate to the **Backups and restore** tab where you see a table with all available backups for your database, including both coupled backups and independent backups.

The backup types can be either _On-demand_ or _Automatic_. Each backup is listed with its type, when the backup was taken, and whether it's a coupled or independent backup.

Click the backup to reveal information for that specific backup, including its full ID and CRN. A **Restore** button or a pre-formatted CLI command is there for restore options.

During the 30-day transition period for {{site.data.keyword.databases-for-postgresql}}, {{site.data.keyword.databases-for-mongodb}}, {{site.data.keyword.databases-for-elasticsearch}},  and {{site.data.keyword.databases-for-redis}}, you can see both coupled and independent backups in this view. The service automatically deletes coupled backups after 30 days.
{: note}

## Managing independent backups
{: #managing-independent-backups}

### Configuring the database instance for independent backups
{: #configuring-instance}

You can configure the following features on the database instance:

| Feature |  Independent backups | Configuration |
|---------|---------------------|---------------------|
| Retention duration | Determines when a backup becomes eligible for deletion. An expiration timestamp is calculated based on the backup creation time and the configured retention period. Backup copies inherit the expiration timestamp of the source backup. Automatic backups and their copies are deleted automatically when the retention period expires. On-demand backups and their copies can be deleted manually after they expire. | Defaults to 30 days and can be configured from 7 to 60 days. The retention period is specified in days. For {{site.data.keyword.databases-for-mysql}}, the retention period is fixed at 30 days and cannot be modified. |
| Preserve backups | Determines whether backups (automatic, on-demand, and backup copies) are preserved if the database instance is deleted. | Set to false by default. Independent backups, except for on-demand backup copies, do not persist after the database instance is hard deleted. You can enable this option on a database instance, but it cannot be disabled after it is enabled. For {{site.data.keyword.databases-for-mysql}}, preserve is disabled by default and cannot be enabled. |
| Start time | Determines the start time of one hour window during which the automatic backup is initiated on the database instance. Automatic backups are performed daily. | Set to a default value at the time of database instance provisioning and cannot be configured. |
{: caption="Configuration features" caption-side="bottom"}

Changes to this configuration apply only to backups that are created after the change is made.
{: note}

You can set the allowed configuration in the provision parameters of the database instance.
For example, the following configuration sets the backups to be preserved even after the database is deleted:
{: cli}

```sh
ibmcloud resource service-instance-create \
  DATABASE_INSTANCE_NAME \
  DATABASE_SERVICE_NAME \
  DATABASE_SERVICE_PLAN_NAME \
  REGION \
  -g RESOURCE_GROUP \
  -p '{
    "dataservices": {
      "backups": {"preserve": true, "retention": "60d"}
    }
  }'
```
{: pre}
{: cli}

You can set the preserve option in the database instance provisioning request. The following example configures the database instance to preserve backups after the database instance is deleted:
{: api}

```sh
curl -X POST \
  https://resource-controller.cloud.ibm.com/v2/resource_instances \
  -H 'Authorization: Bearer <>' \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "<DATABASE_INSTANCE_NAME>",
    "target": "<REGION>",
    "resource_group": "<RESOURCE-GROUP>",
    "resource_plan_id": "<DATABASE_SERVICE_PLAN_NAME>",
    "parameters": {
      "dataservices": {
        "backups": {
          "preserve": true,
          "retention": "60d"
        }
      }
    }
  }'
```
{: pre}
{: api}


You can set an automatic backups configuration by using the following Terraform request:
{: terraform}

Example:

```sh
data "ibm_resource_group" "rg" {
  name = var.resource_group_name
}

resource "ibm_database" "backup_configuration_test" {
  name              = "<DATABASE_INSTANCE_NAME>"
  resource_group_id = data.ibm_resource_group.rg.id
  service = "<DATABASE_SERVICE_NAME>"
  plan    = "<DATABASE_SERVICE_PLAN_ID>"
  location          = "<GEN2-REGION>"
  service_endpoints = "private"
  backups {
    retention = "30d"
    preserve = true
    automatic_backups {
      copy {
        enabled = true
        target = [
          {
            region = "<TARGET-GEN2-REGION>"
          }
        ]
      }
    }
  }
}
```
{: pre}
{: terraform}

### Taking an on-demand backup in the UI
{: #independent-ondemand-backup-ui}
{: ui}

On-demand backups are useful before making major changes to your deployment, such as scaling resources or deleting databases, tables, or collections. You can also use on-demand backups to create backups on a custom schedule.

To create a manual backup in the UI, go to the **Backups and restore** tab of your instance then click **Create backup**. A message is displayed that a backup is in progress, and an on-demand backup is added to the list of available backups.

After the backup provisioning completes, you can see backup details such as the backup CRN, associated database instance and version, region, status, and storage used.

### Creating an independent backup by using the CLI
{: #creating-independent-backup-cli}
{: cli}

To create an on-demand independent backup using the {{site.data.keyword.cloud_notm}} CLI:

```sh
ibmcloud resource service-instance-create \
  BACKUP_INSTANCE_NAME \
  BACKUP_SERVICE_NAME \
  BACKUP_SERVICE_PLAN_NAME \
  REGION \
  -g RESOURCE_GROUP \
  -p '{
    "dataservices": {
      "source_dataservice_crn": "DATABASE_INSTANCE_CRN"
    }
  }'
```
{: pre}

Example:

```sh
ibmcloud resource service-instance-create \
  my-mysql-backup-20260429 \
  databases-independent-backups  \
  databases-independent-backups-gen2-standard \
  us-east \
  -g Default \
  -p '{
    "dataservices": {
      "source_dataservice_crn": "crn:v1:bluemix:public:databases-for-mysql:us-east:a/1234567890:abcd-1234-efgh-5678::"
    }
  }'
```
{: pre}

After provisioning completes, you can view backup details, such as the associated database instance and version, region, status, and storage used, in the **Resource Controller extensions** field of the backup instance.

Following is an example of the output of the command:

```sh
ibmcloud resource service-instance --output JSON crn:v1:staging:public:databases-independent-backups:ca-mon:a/cf8d4161fa0243b9a2a5494cd7ff66b7:4be73b7d-a395-4613-83dd-315a6e573e00:: | jq '.[0].extensions'
{
  "dataservices": {
    "backup": {
      "can_be_deleted_after": "<timestamp after which retention duration expires>",
      "size_gb": <size of the backup in GB>,
      "source_data_service_crn": "<CRN of the database provided at the time of provisioning the backup>",
      "type": "<type of the backup, value is either on_demand or automatic>",
      "version": "major version of the database"
    }
  }
}
```
{: pre}

### Creating an independent backup by using the API
{: #creating-independent-backup-api}
{: api}

To create an on-demand independent backup, send a request to the backup creation endpoint:

```sh
curl -X POST \
  https://resource-controller.cloud.ibm.com/v2/resource_instances \
  -H 'Authorization: Bearer <>' \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "<DATABASE_INSTANCE_NAME>",
    "target": "<REGION>",
    "resource_group": "<RESOURCE-GROUP>",
    "resource_plan_id": "<DATABASE_SERVICE_PLAN_NAME>",
    "parameters": {
      "dataservices": {
        "source_dataservice_crn": "<DATABASE_INSTANCE_CRN>"
      }
    }
  }'
```
{: pre}

Example:

```sh
curl -X POST \
  https://resource-controller.cloud.ibm.com/v2/resource_instances \
  -H 'Authorization: Bearer <>' \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "my-mysql-backup-20260429",
    "target": "us-east",
    "resource_group": "b67d9228670d473097259e2b343de464",
    "resource_plan_id": "databases-independent-backups-gen2-standard",
    "parameters": {
      "dataservices": {
        "source_dataservice_crn": "crn:v1:bluemix:public:databases-for-mysql:us-east:a/1234567890:abcd-1234-efgh-5678::"
      }
    }
  }'
```
{: pre}



### Restoring from an independent backup
{: #restoring-independent-backup}

Independent backups can be restored to a new database instance even if the source instance no longer exists, providing greater flexibility for disaster recovery and data retention scenarios.
{: tip}

Backups are restored to a new instance. After the new instance finishes provisioning, your data in the backup file is restored into the new instance.

By default, the new instance is provisioned with the default disk capacity and the same host profile as the source instance at the time of the backup from which you are restoring. To adjust the resources that are allocated to the new instance, use the optional fields in the UI, CLI, or API to resize the new instance. Allocate enough resources for your data and workload. The restore fails if the instance does not have enough resources, or if the backup contains more storage than the default disk capacity and you do not specify a disk capacity.

Do not delete the backup while the backup is restoring. Before you delete the backup, wait until the new instance is provisioned and the backup is restored. Deleting the database instance also deletes its backups by default.
{: tip}

You have immediate access to the restored database instance, but I/O performance is reduced until hydration completes. Backups cannot be created on the restored instance until hydration is complete. You can track hydration progress by using platform Activity Tracker events. For more information, see [at-events](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-at_events#at_actions_platform).

```sh
curl -X POST \
  https://resource-controller.cloud.ibm.com/v2/resource_instances \
  -H 'Authorization: Bearer <>' \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "<DATABASE_INSTANCE_NAME>",
    "target": "<REGION>",
    "resource_group": "<RESOURCE-GROUP>",
    "resource_plan_id": "<DATABASE_SERVICE_PLAN_NAME>",
    "parameters": {
      "dataservices": {
        "restore_backup_id": "<BACKUP_CRN>"
      }
    }
  }'
```
{: pre}
{: api}

Example:
{: api}

```curl -X POST \
  https://resource-controller.cloud.ibm.com/v2/resource_instances \
  -H 'Authorization: Bearer <>' \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "mysql-restore-abc",
    "target": "us-east",
    "resource_group": "b67d9228670d473097259e2b343de464",
    "resource_plan_id": "databases-for-mysql-gen2-standard",
    "parameters": {
      "dataservices": {
        "restore_backup_id": "crn:v1:bluemix:public:databases-independent-backups:us-east:a/26b19aex04da4475b6e31205fa93248d:793b4f27-7733-4803-917f-de8e055e2deb::"
      }
    }
  }'
```
{: pre}
{: api}

#### Restoring a backup in the UI
{: #independent-restore-backup-ui}
{: ui}

To restore a backup to a new service instance:

1. Click in the corresponding row to expand the options for the backup that you want to restore.
2. Click **Restore**.
3. On the **Provisioning** page, select from some available options.
    - You provide the name of the new service instance.
    - You can choose the initial resource allocation, or expand the resources on the new instance. If you decrease your resource amount, provisioning can fail or your database might not function properly.
4. Click **Restore backup**. The message `restore from backup started` appears. Clicking **Your new instance is available now** takes you to your _Resources List_.

#### Restoring a backup in the CLI
{: #independent-restore-backup-cli}
{: cli}

The Resource Controller supports provisioning of database instances, and provisioning and restoring are the responsibility of the Resource Controller CLI. Use the [`resource service-instance-create`](/docs/cli?topic=cli-ibmcloud_commands_resource#ibmcloud_resource_service_instance_create) command.

```sh
ibmcloud resource service-instance-create INSTANCE_NAME SERVICE_ID-gen2-PLAN_NAME REGION -p '{"dataservices":{"restore_backup_id":"BACKUP_CRN"}}'
```
{: pre}

Example command:

```sh
ibmcloud resource service-instance-create mysql-restore-abc databases-for-mysql databases-for-mysql-gen2-standard us-east -p  '{"dataservices":{"restore_backup_id":"crn:v1:bluemix:public:databases-independent-backups:us-east:a/26b19aex04da4475b6e31205fa93248d:793b4f27-7733-4803-917f-de8e055e2deb::"}}'
```
{: pre}

* Change the value of `INSTANCE_NAME` to the name that you want for your new instance.
* The `SERVICE_ID` is the type of instance (for example, _databases-for-postgresql_, _databases-for-mongodb_, _databases-for-mysql_).
* The `REGION` is where you want the new instance to be located, which can be a different region from the source instance.
* The `BACKUP_CRN` is the CRN of the backup that you want to restore.

The previous command restores a backup to a machine of the same configuration and on the same hosting model as your original deployment.



##### Optional parameters in the CLI
{: #independent-restore-cli-optional}
{: cli}

Optional parameters are available through the CLI. Use them if you need to customize resources, change the hosting model, or use a {{site.data.keyword.keymanagementserviceshort}} key for BYOK encryption on the new instance. See the following example:

```sh
ibmcloud resource service-instance-create INSTANCE_NAME SERVICE_ID gen2-PLAN_NAME REGION -p '{"restore_backup_id":"BACKUP_ID","key_protect_key":"KEY_PROTECT_KEY_CRN", "storage_gb":"DESIRED_DISK_IN_GB", "host_flavor": "HOST_FLAVOR_VALUE"}'
```
{: pre}

Set `host_flavor` to a host profile that meets your data and workload needs. For more information, see [the list of available values](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-isolated-compute&interface=ui).
{: note}

A pre-formatted command for a specific backup is available in detailed view of the backup on the **Backups and restore** tab of your instance's dashboard.
{: tip}

By default, restoring from a backup provisions an instance with the preferred version of the database type, not the version of the instance you restore from. Gen 2 {{site.data.keyword.databases-for}} currently supports only one version per database. When a new version becomes available, you can move to that version by restoring from a backup.

#### Restoring a backup through the API
{: #independent-restore-backup-api}
{: api}

The [Resource Controller API](/docs/apis/resource-controller/resource-controller){: external} supports provisioning and restoring database instances. The create request is a `POST` to the [`/resource_instances`](/docs/apis/resource-controller/resource-controller#create-resource-instance) endpoint.

```sh
curl -X POST \
  https://resource-controller.cloud.ibm.com/v2/resource_instances \
  -H 'Authorization: Bearer <>' \
  -H 'Content-Type: application/json' \
    -d '{
    "name": "<INSTANCE_NAME>",
    "target": "<REGION>",
    "resource_group": "<YOUR-RESOURCE-GROUP>",
    "resource_plan_id": "<SERVICE-ID>",
    "parameters":{
      "restore_backup_id": "<BACKUP_ID>"
    }
  }'
```
{: pre}

The parameters `name`, `target`, `resource_group`, and `resource_plan_id` are all required, and `restore_backup_id` is the backup that you want to restore.
{: important}

* Change the value of `name` to the name that you want for your new instance.
* The `resource_plan_id` is the type of instance (for example, _databases-for-postgresql_, _databases-for-mongodb_,  _databases-for-mysql_).
* The `target` is the region where you want the new instance to be located, which must be a Gen 2 region.
* The `restore_backup_id` is the backup that you want to restore.

The previous command restores a backup to a machine of the same configuration and on the same hosting model as your original deployment.

##### Optional parameters in the API
{: #independent-restore-api-optional}
{: api}

Optional parameters are available through the Resource Controller API. Use them if you need to customize resources, change the host profile, deploy to a specific version, or use a {{site.data.keyword.keymanagementserviceshort}} key for BYOK encryption on the new instance.

If you need to adjust resources, add any of the optional parameters `key_protect_key`, `storage_gb`, `host_flavor` or `version` and their preferred values to the body of the request.

### Backup encryption
{: #independent-backup-encryption}

Independent backups are encrypted at rest with the same encryption as the database instance. If you use {{site.data.keyword.keymanagementserviceshort}} to manage your encryption for the database, your backups are encrypted with the same key. For more information, see [{{site.data.keyword.keymanagementserviceshort}} integration](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-key-protect).

When you restore a backup that was encrypted with a {{site.data.keyword.keymanagementserviceshort}} key, you can use the same key or a different key. If you use a different key, the new instance is encrypted with the new key.



## Business continuity and disaster recovery
{: #independent-backups-bcdr}

Independent backups are a critical component of your business continuity and disaster recovery strategy. Because they persist independently of the source database instance, they provide protection against:

- Accidental database deletion
- Data corruption
- Regional failures (when backups are stored in different regions)

For comprehensive information about business continuity and disaster recovery with {{site.data.keyword.databases-for}}, see:

- [Understanding business continuity and disaster recovery for {{site.data.keyword.databases-for}}](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-bc-dr)
- [Understanding high availability and disaster recovery for {{site.data.keyword.databases-for}}](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-ha-dr)

## Cross-region copy
{: #independent-backups-crc}

Cross-region copy allows you to create a copy of an independent backup in another supported {{site.data.keyword.cloud_notm}} region for disaster recovery and business continuity purposes.

### Availability of cross-region copy
{: #cross-region-copy-availability}

| Database | Supported regions |
| --- | --- |
| {{site.data.keyword.databases-for-postgres}}                      | `ca-mon`, `in-che`, `in-mum` |
| {{site.data.keyword.databases-for-mongodb}} Enterprise            | `ca-mon`, `in-che`, `in-mum` |
| {{site.data.keyword.databases-for-mongodb}} Sharding              | `ca-mon`, `in-che`, `in-mum` |
| {{site.data.keyword.databases-for-elasticsearch}} Enterprise      | `ca-mon`, `in-che`, `in-mum` |
| {{site.data.keyword.databases-for-redis}}                         | `ca-mon`, `in-che`, `in-mum` |
{: caption="Cross-region copy availability" caption-side="bottom"}

A backup can be copied only when it is in the **Active** state. The target region must be different from the source region.

Copied backups are created as independent backup instances in the target region and can be restored only within that region. For example, if a backup exists in `ca-mon` and you want to restore it in `in-che`, you must first create a copy of the backup in `in-che` and then restore from the copied backup.

You can configure automatic cross-region backup copies for a database instance. Only one target region can be configured for backup copies, and it must be different from the database instance region. You can select any supported region as the target region.

You can also disable automatic cross-region backup copies by removing the configured target region from the database instance configuration by using the UI, API, or CLI.

If target regions are not specified and automatic backup copies are enabled, the following default target regions are applied to the database instance.

| Source region | Default target region  |
|---------------|------------------------|
| ca-mon        | None                   |
| in-che        | in-mum                 |
| in-mum        | in-che                 |
{: caption="Default target regions for automatic backup copies" caption-side="bottom"}

### Provisioning an independent backup copy by using the CLI
{: #provisioning-independent-backup-copy-cli}
{: cli}

To provision an independent backup copy on demand, use the following command:

```sh
ibmcloud resource service-instance-create \
  BACKUP_INSTANCE_NAME \
  BACKUP_SERVICE_NAME \
  BACKUP_SERVICE_PLAN_NAME \
  REGION \
  -g RESOURCE_GROUP \
  -p '{
    "dataservices": {
      "source_backup_crn": "BACKUP_CRN"
    }
  }'
```
{: pre}

Example:

```sh
ibmcloud resource service-instance-create \
  my-backup-copy \
  databases-independent-backups \
  databases-independent-backups-gen2-standard \
  ca-mon \
  -g Default \
  -p '{
    "dataservices": {
      "source_backup_crn": "crn:v1:bluemix:public:databases-independent-backups:ca-mon:a/23b09aee04da4545b6e32805fa93249d:c97d1ca8-bfb8-4bcb-a46f-85c6374901ac::"
    }
  }'
```
{: pre}

### Provisioning an independent backup copy by using the API
{: #provisioning-independent-backup-copy-api}
{: api}

To provision an independent backup copy on-demand, use the following command:

```sh
curl -X POST \
  https://resource-controller.cloud.ibm.com/v2/resource_instances \
  -H 'Authorization: Bearer <>' \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "<BACKUP_INSTANCE_NAME>",
    "target": "<REGION>",
    "resource_group": "<RESOURCE-GROUP>",
    "resource_plan_id": "databases-independent-backups-gen2-standard",
    "parameters": {
      "dataservices": {
        "source_backup_crn": "<BACKUP_CRN>"
      }
    }
  }'
```
{: pre}

Example:

```sh
curl -X POST \
  https://resource-controller.cloud.ibm.com/v2/resource_instances \
  -H 'Authorization: Bearer <>' \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "my-backup-copy",
    "target": "<REGION>",
    "resource_group": "b67d9228670d473097259e2b343de464",
    "resource_plan_id": "databases-independent-backups-gen2-standard",
    "parameters": {
      "dataservices": {
        "source_backup_crn": "crn:v1:bluemix:public:databases-independent-backups:ca-mon:a/23b09aee04da4545b6e32805fa93249d:c97d1ca8-bfb8-4bcb-a46f-85c6374901ac::"
      }
    }
  }'
```
{: pre}

{{site.data.keyword.databases-for-mysql}} does not support cross-region copy.
{: note}



### Deleting an independent backup by using the API
{: #deleting-independent-backup-api}
{: api}

To delete an independent backup before its expiration, use the following command:

```sh
curl -X DELETE \
  https://resource-controller.cloud.ibm.com/v2/resource_instances/${INDEPENDENT_BACKUP_ID} \
  -H 'Authorization: Bearer <>'
```
{: pre}

Example:

```sh
curl -X DELETE \
  https://resource-controller.cloud.ibm.com/v2/resource_instances/793b4f27-7733-4803-917f-de8e055e2deb \
  -H 'Authorization: Bearer <>'
```
{: pre}

### Deleting an independent backup by using the CLI
{: #deleting-independent-backup-cli}
{: cli}

To delete an independent backup before its expiration, use the following command:

```sh
ibmcloud resource service-instance-delete BACKUP_CRN --force
```
{: pre}

Example:

```sh
ibmcloud resource service-instance-delete e318275d-f860-4e4e-a63b-271fb4400c26 --force
```
{: pre}

Backups use incremental infrastructure-level volume snapshots. As a result, deleting a backup can increase the storage that the remaining backups use.

Deleting a backup is permanent and cannot be undone. Ensure you no longer need the backup data before deletion.
{: important}



## Next steps
{: #independent-backups-next-steps}

- Learn about [backup pricing](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-pricing#pricing-backup).
- Understand [your responsibilities](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-responsibilities-cloud-databases) for managing backups.

## Transition from coupled backups
{: #migration-from-coupled}

The transition from coupled backups to independent backups varies by database service:

### Databases enabled with independent backups
{: #databases-with-independent-backups}

| Database  | Regions |
|---|---|
| {{site.data.keyword.databases-for-postgresql}}                 | `au-syd`, `ca-mon`, `eu-de`, `eu-es`, `in-che`, `in-mum`, `us-east`, `us-south`, `eu-gb`, `br-sao`, `jp-osa`, `jp-tok`, `ca-tor` |
| {{site.data.keyword.databases-for-mongodb}} Enterprise         | `au-syd`, `ca-mon`, `eu-de`, `eu-es`, `in-che`, `in-mum`, `us-east`, `us-south`, `eu-gb`, `br-sao`, `jp-osa`, `jp-tok`, `ca-tor` |
| {{site.data.keyword.databases-for-mongodb}} Sharding           | `au-syd`, `ca-mon`, `eu-de`, `eu-es`, `in-che`, `in-mum`, `us-east`, `us-south`, `eu-gb`, `br-sao`, `jp-osa`, `jp-tok`, `ca-tor` |
| {{site.data.keyword.databases-for-redis}}                      | `au-syd`, `ca-mon`, `eu-de`, `eu-es`, `in-che`, `in-mum`, `us-east`, `us-south`, `eu-gb`, `br-sao`, `jp-osa`, `jp-tok`, `ca-tor` |
| {{site.data.keyword.databases-for-elasticsearch}}              | `au-syd`, `ca-mon`, `eu-de`, `eu-es`, `in-che`, `in-mum`, `us-east`, `us-south`, `eu-gb`, `br-sao`, `jp-osa`, `jp-tok`, `ca-tor` |
| {{site.data.keyword.databases-for-elasticsearch}} Standard     | `au-syd`, `ca-mon`, `eu-de`, `eu-es`, `in-che`, `in-mum`, `us-east`, `us-south`, `eu-gb`, `br-sao`, `jp-osa`, `jp-tok`, `ca-tor` |
{: caption="{{site.data.keyword.databases-for}} enabled with independent backups" caption-side="bottom"}

The databases listed in the table are transitioning from coupled backups to independent backups in the specified regions.

The service enables independent backups for applicable databases and regions in phases.

During the 30-day transition period:

- Coupled backups and independent backups coexist.
- All new backups are created as independent backups.
- Existing coupled backups continue to function and are automatically deleted after 30 days.
- The UI displays both backup types.
- No action is required. The transition is handled automatically.
- After the 30-day transition period, only independent backups remain.

### MySQL
{: #transition-mysql}

{{site.data.keyword.databases-for-mysql}} supports only independent backups from general availability. There are no coupled backups and no transition period for MySQL deployments.

## Billing for independent backups
{: #independent-backups-billing}

Independent backups are billed as separate service instances:

Free allocation
:   You receive free backup storage equal to the total provisioned disk capacity of your database deployment.

Overage charges
:   Usage beyond the free allocation is charged additionally.

Billing visibility
:   Backup costs appear as separate line items in your billing statement.

The backup copies are fully billable and do not qualify for the free allocation.
  
For detailed pricing information, see [Pricing](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-pricing#pricing-backup).

## Security and compliance
{: #independent-backups-security}

Independent backups maintain the same security standards as your database instances:

Encryption at rest
:   All backups are encrypted using either IBM-managed keys or your own keys through {{site.data.keyword.keymanagementserviceshort}}.

Encryption in transit
:   Data is encrypted during backup creation and restore operations.

Access control
:   IAM policies control who can create, view, and restore backups. For more information, see [Independent backups IAM permissions](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-iam&interface=ui#independent-backups-iam).

## Limitations and restrictions
{: #independent-backups-limitations}

Be aware of the following limitations:

- Bulk operations (bulk copy, bulk delete) are not supported.
- Independent backups cannot be downloaded; use database-specific tools (for example, `mysqldump`, `pg_dump`, or `mongodump`) for local backups.
- For {{site.data.keyword.databases-for-mysql}}, the backup retention duration is fixed at 30 days and cannot be modified.
- You can create up to 50 on-demand backups per database instance.
- On-demand backup on {{site.data.keyword.databases-for-mysql}} is not supported.

## Related resources for independent backups
{: #independent-backups-next-steps-resources}

- Learn about [backup pricing](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-pricing#pricing-backup).
- Understand [your responsibilities](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-responsibilities-cloud-databases) for managing backups.
