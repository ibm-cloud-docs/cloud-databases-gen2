---

copyright:
  years: 2026
lastupdated: "2026-12-09"

keywords: cloud databases, migrating, disk size, memory size, CPU size, resources, cli, postgresql administrator, cloud database cli

subcollection: cloud-databases-gen2

---

{{site.data.keyword.attribute-definition-list}}

# Managing {{site.data.keyword.databases-for}} Gen 2 instances with the CLI
{: #cdb-reference}

[Gen 2]{: tag-purple}


Use the {{site.data.keyword.cloud_notm}} Resource Controller CLI to create, update, and restore Gen 2 database instances, list backups, and manage users and IP addresses.
{: shortdesc}

To manage {{site.data.keyword.databases-for}} on Gen 2 from the command line, use the {{site.data.keyword.cloud_notm}} Resource Controller CLI. For more information, see [General {{site.data.keyword.cloud_notm}} CLI (ibmcloud) commands](/docs/cli?topic=cli-ibmcloud_cli).
The {{site.data.keyword.databases-for}} plug-in supports only Gen 1 instances. For Gen 2 instances, use the Resource Controller CLI as described in this topic.
{: note}

## Creating an instance
{: #ibmcloud-cdb-help-create}

You can create an instance by using the following command:

```sh
ibmcloud resource service-instance-create INSTANCE_NAME SERVICE_NAME SERVICE_PLAN_NAME LOCATION -g RESOURCE_GROUP
```
{: pre}

Example of full command for {{site.data.keyword.databases-for-postgresql}}:

```sh
ibmcloud resource service-instance-create INSTANCE_NAME SERVICE_NAME SERVICE_PLAN_NAME LOCATION -g RESOURCE_GROUP -p '{
   "dataservices":{
      "postgresql": {
         "storage_gb": 10,
         "members": 2,
         "host_flavor": "b3c.8x32.encrypted",
         "version": "NUMBER"
      },
      "encryption": {
         "disk": "crn:v1..."
      },
      "$schema": {
         "version": "1.0.0"
      }
   }
}'
```
{: pre}

Example of full command for {{site.data.keyword.databases-for-mongodb}}:

```sh
ibmcloud resource service-instance-create INSTANCE_NAME SERVICE_NAME SERVICE_PLAN_NAME LOCATION -g RESOURCE_GROUP -p '{
   "dataservices":{
      "mongodb": {
         "storage_gb": 10,
         "host_flavor": "b3c.8x32.encrypted",
         "version": "NUMBER"
      },
      "encryption": {
         "disk": "crn:v1..."
      },
      "$schema": {
         "version": "1.0.0"
      }
   }
}'
```
{: pre}



Example of full command for {{site.data.keyword.databases-for-mysql}}:

```sh
ibmcloud resource service-instance-create INSTANCE_NAME SERVICE_NAME SERVICE_PLAN_NAME LOCATION -g RESOURCE_GROUP -p '{
   "dataservices":{
      "mysql": {
         "storage_gb": 10,
         "members": 2,
         "host_flavor": "b3c.8x32.encrypted",
         "version": "NUMBER"
      },
      "encryption": {
         "disk": "crn:v1..."
      },
      "$schema": {
         "version": "1.0.0"
      }
   }
}'
```
{: pre}

Example of full command for {{site.data.keyword.databases-for-redis}}:

```sh
ibmcloud resource service-instance-create INSTANCE_NAME SERVICE_NAME SERVICE_PLAN_NAME LOCATION -g RESOURCE_GROUP -p '{
   "dataservices":{
      "redis": {
         "storage_gb": 10,
         "members": 2,
         "host_flavor": "b3c.8x32.encrypted",
         "version": "NUMBER"
      },
      "encryption": {
         "disk": "crn:v1..."
      },
      "$schema": {
         "version": "1.0.0"
      }
   }
}'
```
{: pre}

Example of full command for {{site.data.keyword.databases-for-elasticsearch}}:

```sh
ibmcloud resource service-instance-create INSTANCE_NAME SERVICE_NAME SERVICE_PLAN_NAME LOCATION -g RESOURCE_GROUP -p '{
   "dataservices":{
      "elasticsearch": {
         "storage_gb": 10,
         "members": 2,
         "host_flavor": "b3c.8x32.encrypted",
         "version": "NUMBER"
      },
      "encryption": {
         "disk": "crn:v1..."
      },
      "$schema": {
         "version": "1.0.0"
      }
   }
}'
```
{: pre}

## Getting information about your instance
{: #ibmcloud-cdb-getting-info}

To get instance information, run the following command:

```sh
ibmcloud resource service-instance INSTANCE_NAME -o JSON
```
{: pre}

## Updating your instance
{: #ibmcloud-cdb-update-instance}

To update your instance, such as to scale it or to change other settings, run the following command:

```sh
ibmcloud resource service-instance-update INSTANCE_NAME -p '{"FIELDS_TO_UPDATE"}'
```
{: pre}

Example of full updates for {{site.data.keyword.databases-for-postgresql}}:

```sh
ibmcloud resource service-instance-update INSTANCE_NAME -p '{
   "dataservices":{
      "postgresql": {
         "storage_gb": 10, <------ Change to your preferred value
         "members": 2, <------ Change to your preferred value
         "host_flavor": "b3c.8x32.encrypted" <------ Change to your preferred value
      }
   }
}'
```
{: pre}

Example of full updates for {{site.data.keyword.databases-for-mongodb}}:

```sh
ibmcloud resource service-instance-update INSTANCE_NAME -p '{
   "dataservices":{
      "mongodb": {
         "storage_gb": 10, <------ Change to your preferred value
         "host_flavor": "b3c.8x32.encrypted" <------ Change to your preferred value
      }
   }
}'
```
{: pre}

Example of full updates for {{site.data.keyword.databases-for-mysql}}:

```sh
ibmcloud resource service-instance-update INSTANCE_NAME -p '{
   "dataservices":{
      "mysql": {
         "storage_gb": 10, <------ Change to your preferred value
         "members": 2, <------ Change to your preferred value
         "host_flavor": "b3c.8x32.encrypted" <------ Change to your preferred value
      }
   }
}'
```
{: pre}

Example of full updates for {{site.data.keyword.databases-for-redis}}:

```sh
ibmcloud resource service-instance-update INSTANCE_NAME -p '{
   "dataservices":{
      "redis": {
         "storage_gb": 10, <------ Change to your preferred value
         "members": 2, <------ Change to your preferred value
         "host_flavor": "b3c.8x32.encrypted" <------ Change to your preferred value
      }
   }
}'
```
{: pre}

Example of full updates for {{site.data.keyword.databases-for-elasticsearch}}:

```sh
ibmcloud resource service-instance-update INSTANCE_NAME -p '{
   "dataservices":{
      "elasticsearch": {
         "storage_gb": 10, <------ Change to your preferred value
         "members": 2, <------ Change to your preferred value
         "host_flavor": "b3c.8x32.encrypted" <------ Change to your preferred value
      }
   }
}'
```
{: pre}

## Restoring an {{site.data.keyword.databases-for-postgresql}} or {{site.data.keyword.databases-for-mongodb}} instance
{: #ibmcloud-cdb-restore-instance}

```sh
ibmcloud resource service-instance-create INSTANCE_NAME SERVICE_NAME SERVICE_PLAN_NAME LOCATION -g RESOURCE_GROUP -p '{
   "dataservices":{
      "restore_backup_id": "crn:v1...123-456-7890"
   }
}'
```
{: pre}

## Create and list backups
{: #ibmcloud-cdb-create-backups}

The CLI doesn't currently support creating or listing backups. To create or list a backup, use the UI.

## Managing users
{: #ibmcloud-cdb-manage-users}

To create a user:

```sh
ibmcloud resource service-key-create NAME [ROLE_NAME] ( --instance-id SERVICE_INSTANCE_ID | --instance-name SERVICE_INSTANCE_NAME) [--service-id SERVICE_ID]
```
{: pre}

To delete a user:

```sh
ibmcloud resource service-key-delete ( NAME | ID ) [-g RESOURCE_GROUP]
```
{: pre}

You can't update a user for Gen 2 instances.
{: note}
