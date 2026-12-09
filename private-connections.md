---

copyright:
  years: 2026
lastupdated: "2026-12-09"

keywords: postgresql, databases, gen 2, postgresql connection strings, postgresql connection ibm application

subcollection: cloud-databases-gen2

---

{{site.data.keyword.attribute-definition-list}}


# Connecting to {{site.data.keyword.databases-for}} with private endpoints
{: #private-endpoints-gen2}

[Gen 2]{: tag-purple}

Connect privately to Gen 2 {{site.data.keyword.databases-for}} by using Virtual Private Endpoints (VPEs) in your {{site.data.keyword.cloud_notm}} VPC through a VSI, VPN, or on-premises gateway.
{: shortdesc}

Gen 2 {{site.data.keyword.databases-for}} enable a secure by default approach using private connections enabled by Virtual Private Endpoints (VPE).
{{site.data.keyword.cloud}} uses private endpoints that restrict access to your internal network, protecting your data and applications from unwanted access and security vulnerabilities.

Private endpoints also provide greater control over network traffic to your databases for better visibility and enable you to demonstrate adherence to compliance and regulatory requirements. 

This document covers all of the Gen 2 {{site.data.keyword.databases-for}}: {{site.data.keyword.databases-for-postgresql}} and {{site.data.keyword.databases-for-mongodb}}. Setting up Virtual Private Endpoints incurs costs, and network transfer charges apply to {{site.data.keyword.cloud_notm}} VPC services using private endpoints. Charges are based on the volume of data transferred and follow a tiered pricing model. Use the [Cost estimator](https://cloud.ibm.com/estimator){: external} to calculate an estimate based on your projected usage.
{: note}

## Options to connect to your VPC instance through private endpoints
{: #methods-privateendpoints}

You can access your instance from your local device or non-VPC client through private endpoints. VPE for VPC provides secure connectivity to services and instances from your VPC network. The instructions to connect to your Gen 2 (VPC) instance depend on where you're connecting from and where your application is running.

1. VPE through a VSI. This method uses a Virtual Server Instance (VSI) in your Virtual Private Cloud (VPC) and a Virtual Private Endpoint (VPE). Together they provide secure, private connectivity between resources in the VPC and external {{site.data.keyword.cloud_notm}} services.
1. Use VPN connection established through a VPE (Client to Site). The VPN lets you connect and manage from a local laptop or client through the VPC and VPE. For more information, see [Client to Site](/docs/vpc?topic=vpc-vpn-client-to-site-overview).
1. Use a VPC/VPN gateway for secure and private on-premises access to cloud resources. For more information, see [Site to Site](/docs/solution-tutorials?topic=solution-tutorials-vpc-site2site-vpn).

## Establishing Virtual Private Endpoints through a VSI
{: #howto-privateendpoints}

### Step 1: Create a VPC
{: #howto-privateendpoints-vsi1}

Use {{site.data.keyword.cloud_notm}} instructions to [create a Virtual Private Cloud (VPC)](/infrastructure/network/vpcs). Ensure that the VPC is in the same region as your database deployment.

### Step 2: Create a VSI and an SSH key
{: #howto-privateendpoints-vsi2}

1. Provision a VSI within the VPC using [instructions for creating virtual server instances](/docs/vpc?topic=vpc-creating-virtual-servers&interface=ui) in the [Virtual server instances for VPC UI](/infrastructure/compute/vs). Assign a floating IP to the VSI to allow external SSH access (optional for testing).
2. Generate and attach an SSH key for secure login. For detailed instructions on how to create an SSH key pair, see [Getting started with SSH Keys](/docs/vpc?topic=vpc-ssh-keys&interface=ui).
3. Once the key pair is ready, move the private key into the `~/.ssh` directory on your local machine to follow best practises for secure SSH key management.
4. Change the permissions of the private key. This makes the key read-only to the file owner. On Unix-like systems such as macOS, run the following command:

    ```sh
    chmod 400 ~/.ssh/NAME_OF_THE_SSH_KEY
    ```
    {: pre}

5. SSH into your VSI using the following command:

    ```sh
    ssh -i ~/.ssh/NAME_OF_THE_SSH_KEY vpcuser@FLOATING_IP_ADDRESS
    ```
    {: pre}

### Step 3: Create a VPE
{: #howto-privateendpoints-vsi3}

In the {{site.data.keyword.cloud_notm}} console, click the menu icon and select **VPC Infrastructure > Network > Virtual private endpoint gateways**. Create a VPE for your {{site.data.keyword.databases-for}} instances with [these instructions](/docs/vpc?topic=vpc-about-vpe).

Bind the VPE to your VPC and subnet.

### Step 4: Update VPC security groups
{: #howto-privateendpoints-vsi4}

Modify the security group to allow outbound traffic from your VSI to the database instance. Ensure ports required by your database (for example, Postgresql or MongoDB) are open.

### Step 5: Create a service key for your database
{: #howto-privateendpoints-vsi5}

Use {{site.data.keyword.cloud_notm}} CLI or UI to create a service key for the database. The service key contains the information that is needed to access the database.

### Step 6: Connect to your database with private endpoints
{: #howto-privateendpoints-vsi6}

Install and verify the required database client, and connect to the database using the connection details from the service key. This command varies depending on the database. The instructions required per database are listed in the following table.

| Service | Client tool | Sample command |
| --- | --- | --- |
| {{site.data.keyword.databases-for-postgresql}} | `psql` | You can connect to the VSI from a local environment by sending the root certificate from a local machine to a VSI: `$ PGPASSWORD=PASSWORD psql`. You can verify your connection with the following command (optional): `\list` |
| {{site.data.keyword.databases-for-mongodb}} | `mongosh` | You can verify your connection with the following command:`--eval "db.stats()"` |
{: caption="Client tools and example connection commands for private access" caption-side="bottom"}

### Step 7 (optional): Connect to your database from your local machine
{: #howto-privateendpoints-vsi7}

To connect to your database from your local machine, use SSH port forwarding (an SSH tunnel) through the VSI to the database's VPE endpoint. This requires the VSI to have a floating IP.

1. Open the SSH tunnel by running the following command on your local machine. Leave this terminal open while you use the tunnel.

    ```sh
    ssh -i ~/.ssh/NAME_OF_THE_SSH_KEY -N -L LOCAL_PORT:VPE_HOSTNAME:DATABASE_PORT vpcuser@FLOATING_IP_ADDRESS
    ```
    {: pre}

    | Variable | Description |
    | --- | --- |
    | `NAME_OF_THE_SSH_KEY` | The private key file that you created in [Step 2](#howto-privateendpoints-vsi2). |
    | `LOCAL_PORT` | An unused port on your local machine, for example `5432` for {{site.data.keyword.databases-for-postgresql}}. |
    | `VPE_HOSTNAME` | The hostname of your database from the service key that you created in [Step 5](#howto-privateendpoints-vsi5). |
    | `DATABASE_PORT` | The port of your database from the service key. |
    | `FLOATING_IP_ADDRESS` | The floating IP address of your VSI. |
    {: caption="SSH port forwarding variables" caption-side="bottom"}

    The `-N` option opens the tunnel without running a remote command, and the `-L` option forwards connections on `LOCAL_PORT` on your local machine through the VSI to `VPE_HOSTNAME:DATABASE_PORT`.

2. In a second terminal, connect your local database client to `localhost` on `LOCAL_PORT` instead of the VPE hostname. For example, for {{site.data.keyword.databases-for-postgresql}}:

    ```sh
    PGUSER=USERNAME \
    PGPASSWORD='PASSWORD' \
    psql 'host=localhost port=LOCAL_PORT dbname=postgres'
    ```
    {: pre}

    TLS hostname verification (`PGSSLMODE=verify-full`) fails when you connect to `localhost` because the certificate is issued for the VPE hostname. Use a less strict `PGSSLMODE`, or map the VPE hostname to `127.0.0.1` in your local `hosts` file.
    {: note}

## Establishing Virtual Private Endpoints using a VPN connection
{: #howto-privateendpoints-vpn}

Use a VPN to connect to a VPC and access a VPE. The VPN lets you connect and manage your instance from a local laptop or client through the virtual private endpoint in your VPC.

### Step 1: Create a VPC
{: #howto-privateendpoints-vpn1}

Use {{site.data.keyword.cloud_notm}} instructions to [create a Virtual Private Cloud (VPC)](/infrastructure/network/vpcs). Ensure the VPC is in the same region as your database deployment.

### Step 2: Create a VPE
{: #howto-privateendpoints-vpn2}

1. In the {{site.data.keyword.cloud_notm}} console, click the menu icon and select **VPC Infrastructure > Network > Virtual private endpoint gateways**. Create a VPE for your {{site.data.keyword.databases-for}} instances with [these instructions](/docs/vpc?topic=vpc-about-vpe).
1. Bind the VPE to your VPC and subnet.

### Step 3: Update VPC security groups
{: #howto-privateendpoints-vpn3}

Modify the security group to allow outbound traffic from your VSI to the database instance. Ensure ports required by your database (for example, Postgresql or MongoDB) are open.

### Step 4: Create the VPN server
{: #howto-privateendpoints-vpn4}

1. Create an {{site.data.keyword.cloud_notm}} [secrets manager instance](/docs/secrets-manager?topic=secrets-manager-create-instance&interface=ui).
1. Create a certificate engine in secrets mananger and generate a certificate for the VPN server.
1. Create IAM service to service authorisation for the VPN server to secrets manager to enable the VPN server to securely retrieve the certificate.
1. Create a VPN server for VPC, specifying the VPC created in step 1. Configure it to use the certificate stored in secrets manager.

You have now set up a VPN server that allows you to establish a secure tunnel to the VPC.

### Step 5: Connect to the VPN
{: #howto-privateendpoints-vpn5}

Download the VPN client file and use a VPN client to connect to the VPN.

### Step 6: Connect to your database with private endpoints
{: #howto-privateendpoints-vpn7}

| Service   | Client tool |
|-----------|-------------|
| {{site.data.keyword.databases-for-postgresql}}    | `psql`  |
| {{site.data.keyword.databases-for-mongodb}}       | `mongosh` |
{: caption="Client tools for private access via VPN" caption-side="bottom"}

#### {{site.data.keyword.databases-for-postgresql}} (`psql`)
{: #howto-privateendpoints-vpn7-psql}

```bash
PGUSER=USERNAME \
PGPASSWORD='PASSWORD' \
PGSSLMODE=verify-full \
PGSSLROOTCERT=system \
psql 'host=HOSTNAME port=5432 dbname=postgres'
```
{: pre}

Verify your connection by listing the databases:

```sh
\list
```
{: pre}

#### {{site.data.keyword.databases-for-mongodb}} (`mongosh`)
{: #howto-privateendpoints-vpn7-mongosh}

```bash
mongosh \
  -u USERNAME \
  -p 'PASSWORD' \
  --tls \
  --authenticationDatabase admin \
  --host "replset/HOST-0:27017,HOST-1:27017,HOST-2:27017" \
  --eval "db.stats()"
```
{: pre}

## Establishing VPC/VPN gateway from on-premise
{: #howto-privateendpoints-site2site}

Use a VPC/VPN gateway for secure and private on-premises access to cloud resources.

### Step 1: Create a VPC
{: #howto-privateendpoints-site2site1}

Use {{site.data.keyword.cloud_notm}} instructions to [create a Virtual Private Cloud (VPC)](/infrastructure/network/vpcs).
Ensure the VPC is in the same region as your database deployment.

### Step 2: Create a VPE
{: #howto-privateendpoints-site2site2}

1. In the {{site.data.keyword.cloud_notm}} console, click the menu icon and select -> VPC Infrastructure -> Network -> Virtual private endpoint gateways. Create a VPE for your {{site.data.keyword.databases-for}} instances with [these instructions](/docs/vpc?topic=vpc-about-vpe).
1. Bind the VPE to your VPC and subnet.

### Step 3: Update VPC security groups
{: #howto-privateendpoints-site2site3}

Update security groups with rules to allow traffic between the VPN and Gateway and VPE.

### Step 4: Build your connection by creating a VPN
{: #howto-privateendpoints-site2site4}

1. Create a VPN Gateway in the VPC.
2. Use [strongSwan](https://www.strongswan.org/){: external}, a popular VPN Gatewayto simulate an on-premise VPN Gateway.
3. Configure DNS resolution to route queries through {{site.data.keyword.cloud_notm}} DNS resolver.

### Step 5: Log in to the network
{: #howto-privateendpoints-site2site5}

Log in to the network by connecting through the VPN. When the service-to-service VPN is active, the secure connection path works automatically, allowing access to the on-premise VSI and cloud bastion host.

### Step 6: Connect to your database with private endpoints
{: #howto-privateendpoints-site2site6}

Connect to your database from an on-premise location by installing and verifying the required client. The clients for each database are shown in the following table:

| Service   | Client tool |
|-----------|-------------|
| {{site.data.keyword.databases-for-postgresql}}   | `psql`  |
| {{site.data.keyword.databases-for-mongodb}}      | `mongosh` |
{: caption="Client tools for private access via a site-to-site VPN" caption-side="bottom"}

#### {{site.data.keyword.databases-for-postgresql}} (`psql`)
{: #howto-privateendpoints-site2site6-psql}

```bash
PGUSER=USERNAME \
PGPASSWORD='PASSWORD' \
PGSSLMODE=verify-full \
PGSSLROOTCERT=system \
psql 'host=HOSTNAME port=5432 dbname=postgres'
```
{: pre}

Optionally, verify your connection by listing the databases:

```sh
\list
```
{: pre}

#### {{site.data.keyword.databases-for-mongodb}} (`mongosh`)
{: #howto-privateendpoints-site2site6-mongosh}

```bash
mongosh \
  -u USERNAME \
  -p 'PASSWORD' \
  --tls \
  --authenticationDatabase admin \
  --host "replset/HOST-0:27017,HOST-1:27017,HOST-2:27017" \
  --eval "db.stats()"
```
{: pre}
