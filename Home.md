# CAVE Infrastructure Wiki

Welcome to the CAVE (Connectome Annotation Versioning Engine) Infrastructure Wiki. This guide is designed to help you manage and maintain the CAVE system used for connectomics research and proofreading.

---

## Table of Contents

1. [Getting Started](#getting-started)
2. [Deployment](#deployment)
3. [Regular Tasks](#regular-tasks)
   - [User Management](#user-management)
   - [Token Management](#token-management)
   - [Updating Microservices](#updating-microservices)
   - [Materialization](#materialization)
4. [Troubleshooting & Debugging](#troubleshooting--debugging)
5. [Useful Links & Resources](#useful-links--resources)

---

## Getting Started

### System Requirements

The CAVE web services are designed to be deployed on Google Cloud. To deploy and manage these services, you need:

- A Google Cloud account with appropriate permissions
- A computer running Linux or Mac OS X (Windows is not supported)
- A registered domain name with DNS control
  - Brain-wire.org / brain-wire-test.org are maintained by [Squarespace](https://domains.squarespace.com/). Ask to share credentials to Jinhan Choi or Jakob Troidl.

### Prerequisites

Before working with CAVE infrastructure, ensure you have:

- Google Cloud SDK (`gcloud`) installed and configured
- `kubectl` (Kubernetes command-line tool) installed
- Helm installed (for Kubernetes package management)
- Docker Desktop (required for some local operations)
- Access to the appropriate Google Cloud projects

### Required Google Cloud Permissions

You need one of these permission sets:

**Permissions:**
Need permissions for three projects

1. [lcht-cave](https://console.cloud.google.com/home/dashboard?project=lcht-cave)

- Project ID: lcht-cave
- Project that lchtman lab paid for CAVE microservices
- Editor / Kubernates Engine Admin / Organization Administrator

2. [lcht-goog-temp-cave](https://console.cloud.google.com/home/dashboard?project=lcht-goog-cave-temp)

- Project ID: lcht-goog-cave-temp
- Project that Google paid for Bigtable
- Editor / Bigtable User

3. [Lichtman-Google Connectomics](https://console.cloud.google.com/home/dashboard?project=lcht-goog-connectomics)

- Project ID: lcht-goog-connectomics
- Project that Google paid for original HO1 data hosted in BigQUery
- Viewer / Storage Admin / Service Account Admin

4. [engert-goog-connectomics](https://console.cloud.google.com/home/dashboard?project=engert-goog-connectomics)

- Project ID: engert-goog-connectomics
- Project that Google paid for original Fish1 data hosted in BigQUery
- Viewer / Storage Admin / Service Account Admin

### Setting Up Your Environment

**Step 1: Set your Google Cloud project**

```bash
gcloud config set project lcht-cave
```

**Step 2: Connect to the Kubernetes clusters**

For the global cluster:

```bash
gcloud container clusters get-credentials daf-globalv2 --zone=us-east1-b
```

For the local cluster:

```bash
gcloud container clusters get-credentials daf-localv5 --zone=us-east1-b
```

**Step 3: Verify your connection**

Check that pods are running:

```bash
kubectl get pods
```

**Step 4: Switch between clusters (contexts)**

Use this command to switch between different Kubernetes contexts:

```bash
kubectx
```

---

## Deployment

### Cluster Deployment

- Refer [CAVE: Deployment Protocol](https://docs.google.com/document/d/1C110QZEWdE4NnAIR7HLStKhff3d4Ha60VJ_W09akj3c/edit?usp=sharing) document
- lcht-cave hosts one global kubernates cluster and two local kubernates clusters, each local cluster hosts microservices for H01 and Fish1 dataset.
- Because of Pychunkedgraph version discrepancy, we had to use seperate local clusters.
- H01 uses PCG v2, Fish1 uses PCG v3.

## New Dataset Ingestion to CAVE

- Refer [CAVE pipelines](https://github.com/seung-lab/CAVEpipelines/tree/main) repository for details

## Regular Tasks

There are three admin pages.

- [Admin](https://global.brain-wire-test.org/sticky_auth/admin/)
  - Create a new user account, manage permissions
- [Infoservice Admin](https://global.brain-wire-test.org/info/admin/)
  - Edit datastack info, segmentation source, skeleton source, synapse table, etc.
- [Middle auth admin](https://global.brain-wire-test.org/sticky_auth/flask_admin/)
  - Add a new pychunkedgraph to service table

### User Management

#### Creating a New User Account

1. Go to the admin panel: https://global.brain-wire-test.org/sticky_auth/admin/#/user
2. Click "create"
3. Fill in the user's information, name / email / Affiliation
4. Assign the user to appropriate groups

#### Understanding Groups and Permissions

Users are organized into groups, and groups have permissions to view or edit datasets.

**Available Groups:**

| Group                | Description                                     |
| -------------------- | ----------------------------------------------- |
| default              | All new users are added here automatically      |
| h01_editors          | Can view and edit H01 data, proofreaders        |
| h01_public_editors   | Can view and edit H01 public data (datastack)   |
| fish1_editors        | Can view and edit Fish1 data, proofreaders      |
| fish1_public_editors | Can view and edit Fish1 public data (datastack) |
| h01_admin            | Administrative access to H01                    |

**Permission Matrix for H01:**

| Dataset    | default (group) | h01_editors (group) | h01_public_editors (group) |
| ---------- | --------------- | ------------------- | -------------------------- |
| h01_edit   | View only       | View + Edit         | View + Edit                |
| h01_public | View only       | View only           | View + Edit                |

**Permission Matrix for Fish1:**

| Dataset      | default (group) | fish1_editors (group) |
| ------------ | --------------- | --------------------- |
| fish1_edit   | No access       | View + Edit           |
| fish1_public | No access       | View only             |

#### Important Note About Proofreading Access

If a proofreader is no longer working or having issues accessing the system, check if the `h01_editors` or `fish1_editors` group needs to be removed from their user profile.

#### Viewing Users in a Group (Using Python)

```python
from caveclient import CAVEclient
client = CAVEclient()
client.auth.get_group_users(group_id=1)  # 1 = default group
```

**Group ID Reference:**

- 1: default
- 2: h01_editors
- 3: h01_public_editors
- 4: fish1_editors
- 5: h01_admin
- 6: fish1_public_editors

---

### Token Management

Tokens authenticate services and users. They need periodic renewal.

#### Renewing Service Account Tokens

Three main service accounts require periodic token renewal:

[**1. google-secret.json**](https://console.cloud.google.com/iam-admin/serviceaccounts/details/106706781982961709966/keys?project=lcht-goog-cave-temp)

- PROJECT_NAME: lcht-goog-cave-temp
- SERVICE_ACCOUNT: cloud-volume-pcg-v1
- Purpose: Bigtable administrator access

[**2. h01-pychunkedgraph-google-secret.json**](https://console.cloud.google.com/iam-admin/serviceaccounts/details/108343915140079938915/keys?project=lcht-goog-connectomics)

- PROJECT_NAME: Lichtman-Google Connectomics
- SERVICE_ACCOUNT: h01-pcg-bucket
- Purpose: Storage access for the pychunkedgraph

[**3. fish1-pychunkedgraph-google-secret.json**](https://console.cloud.google.com/iam-admin/serviceaccounts/details/116087948829635541606/keys?hl=en&project=engert-goog-connectomics)

- PROJECT_NAME: engert-goog-connectomics
- SERVICE_ACCOUNT: fish1-pcg-bucket
- Purpose: Storage access for the pychunkedgraph

#### Step-by-Step Token Renewal Process

1. **Create a new key:**

   - Go to Google Cloud Console of PROJECT_NAME > IAM & Admin > Service Accounts
   - Click the SERVICE_ACCOUNT name
   - On Keys tab, click Add Key > Create new key
   - Download the JSON file

2. **Update secret file:**

   - Open the downloaded JSON file
   - Copy the contents to `$DEPLOYMENT_ROOT/secrets/DEPLOYMENT_NAME/FILE_NAME.json`

3. **Update secrets:**

   - Verify you have `gcloud_keys` folders with DEPLOYMENT_NAME subfolders (e.g.`globalv2`, `localv5`, or `pcgv3lv1`)
   - Check your current cluster: `kubectx` and `kubectl get pods`
   - Run for both global and local:
     ```bash
     ./infrastructure/$ENVIRONMENT/secrets.sh DEPLOYMENT_NAME
     ```

4. **Verify the update:**
   - Check created date in: Google Cloud Console > Kubernetes Engine > Workloads > pychunkedgraph > Configuration
   - Check service status: `kubectl get pods`
   - Visit Neuroglancer and verify mesh rendering works

### Updating Microservices

#### General Update Process

1. **Apply the updates:**
   ```bash
   ./infrastructure/local/update_service.sh
   ```

#### Updating Materialization Service

1. Increase `MATERIALIZE_CONFIG_VERSION` in your environment file
2. Run the service update script

#### Check Service Status

```bash
kubectl get pods
```

---

### Materialization

Materialization creates versioned snapshots of annotation data.

#### Triggering Materialization for a New Table

1. Go to: https://local.brain-wire-test.org/materialize/api/doc

2. First, ingest the annotations:

   - Use endpoint: `/v2/materialize/run/ingest_annotations/datastack/{datastack_name}`

3. Then, run the complete workflow:
   - Use endpoint: `/v2/materialize/run/complete_workflow/datastack/{datastack_name}`

#### Handling Large Tables (1M+ rows)

For tables with over 1 million rows:

- Run spatial Lookup workflow `/v2/run/spatial_lookup/datastack/{datastack_name}/{table_name}`
  with options of `supervoxel_batch_size:25`.
- If workflow is stopped, retrigger with `resume_from_checkpoint: true`

---

## Troubleshooting & Debugging

### Viewing Pod Status

```bash
# List all pods
kubectl get pods

# Watch pods in real-time
watch kubectl get pods

# Get detailed pod information
kubectl describe pod <pod-name>

# View pod logs
kubectl logs <pod-name>
```

### Common Errors and Solutions

#### CrashLoopBackoff Error

**Symptom:** Pod repeatedly crashes and restarts.

**Diagnosis:**

```bash
kubectl logs <pod-name>
```

**Common causes:**

1. **JSON Decode Error in Materialization:**

   ```
   json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0)
   ```

   **Solution:** Add these environment variables:

   ```bash
   export LIMITS_QUERY_PER_MINUTE=300
   export LIMITS_FAST_QUERY_PER_MINUTE=2000
   export LIMITER_URI=redis://${PCG_REDIS_IP}/0
   export MAT_LIMITER_CATEGORIES={\"query\":\"${LIMITS_QUERY_PER_MINUTE}/minute\",\"fast_query\":\"${LIMITS_FAST_QUERY_PER_MINUTE}/minute\"}
   ```

2. **Insufficient Memory:**
   - Increase the machine type (e.g., upgrade to `e2-standard-2`)

#### Redis Connection Timeout

**Symptom:** V3 endpoints timeout while V2 works.

**Solution:**

1. Check Redis instance network configuration in Memorystore console
2. Verify authorized network matches cluster network
3. Recreate Redis instance if needed

#### Meshworker OOMKilled

**Symptom:** Meshworker pods crash with `OOMKilled` status.

**Diagnosis:**

1. Check Pub/Sub console for backed up messages
2. Look at "oldest unacked message age"

**Solution:**

1. Try increasing meshworker memory
2. If that fails, purge messages and manually remesh

#### Scaling Issues (OAuth Token Error)

**Symptom:** Error about OAuth 2 access token when scaling nodes.

**Workaround:**

1. Create 1 node via command line
2. Scale up manually in Google Cloud Console

### Deleting Stuck Pods

```bash
# List all deployments
kubectl get deployments --all-namespaces

# Delete a deployment
kubectl delete -n NAMESPACE deployment DEPLOYMENT
```

### Connecting to a Pod

```bash
kubectl -it exec <pod-name> -c <container-name> -- bash
```

### Flushing Redis Messages

```bash
# Connect to celery pod
kubectl -it exec celery-xxxx -c celery -- bash

# Inside the pod
apt update
apt install redis
redis-cli -h REDIS_HOST
DBSIZE
FLUSHDB
```

### Database Administration with Adminer

```bash
./infrastructure/local/run_cloudsql_proxy.sh localv5
```

**Note:** Docker Desktop must be running first.

---

## Useful Links & Resources

### Admin Interfaces

| Purpose             | URL                                                                       |
| ------------------- | ------------------------------------------------------------------------- |
| User Management     | https://global.brain-wire-test.org/sticky_auth/admin/#/user               |
| Dataset Permissions | https://global.brain-wire-test.org/sticky_auth/admin/#/dataset            |
| Group Management    | https://global.brain-wire-test.org/sticky_auth/admin/#/group              |
| Datastack Admin     | https://global.brain-wire-test.org/info/admin/                            |
| Service Tables      | https://global.brain-wire-test.org/sticky_auth/flask_admin/servicetable/  |
| Service Accounts    | https://global.brain-wire-test.org/auth/admin/index.html#/service_account |

### API Documentation

| Service             | URL                                                   |
| ------------------- | ----------------------------------------------------- |
| Materialization API | https://local.brain-wire-test.org/materialize/api/doc |
| Annotation API      | https://local.brain-wire-test.org/annotation/api/doc  |
| Info Service        | https://global.brain-wire-test.org/info               |

### Google Cloud Resources

| Resource      | URL                                                 |
| ------------- | --------------------------------------------------- |
| Cloud Quotas  | https://console.cloud.google.com/iam-admin/quotas   |
| Pub/Sub       | https://console.cloud.google.com/cloudpubsub/       |
| BigTable      | https://console.cloud.google.com/bigtable/instances |
| Cloud Storage | https://console.cloud.google.com/storage/browser    |
| Cloud SQL     | https://console.cloud.google.com/sql/instances      |

### GitHub Repositories

| Repository                                                                  | Purpose                   |
| --------------------------------------------------------------------------- | ------------------------- |
| [CAVEdeployment](https://github.com/seung-lab/CAVEdeployment)               | Deployment scripts        |
| [CAVEclient](https://github.com/seung-lab/CAVEclient)                       | Python client for CAVE    |
| [PyChunkedGraph](https://github.com/seung-lab/PyChunkedGraph)               | Segmentation backend      |
| [MaterializationEngine](https://github.com/seung-lab/MaterializationEngine) | Materialization service   |
| [AnnotationEngine](https://github.com/seung-lab/AnnotationEngine)           | Annotation service        |
| [middle_auth](https://github.com/seung-lab/middle_auth)                     | Authentication service    |
| [cloud-volume](https://github.com/seung-lab/cloud-volume)                   | Image/segmentation access |

### Client Libraries

| Library     | Purpose              | Documentation                                                             |
| ----------- | -------------------- | ------------------------------------------------------------------------- |
| CAVEclient  | Access CAVE services | [Docs](https://caveclient.readthedocs.io/)                                |
| CloudVolume | Access images/meshes | [README](https://github.com/seung-lab/cloud-volume/blob/master/README.md) |
| MeshParty   | Mesh analysis        | [Docs](https://meshparty.readthedocs.io/)                                 |
| Navis       | Neuron analysis      | [Docs](https://navis.readthedocs.io/)                                     |

### Token Creation

| Purpose          | URL                                                         |
| ---------------- | ----------------------------------------------------------- |
| Create New Token | https://global.brain-wire-test.org/auth/api/v1/create_token |

---

## Quick Reference Commands

```bash
# View pods
kubectl get pods
watch kubectl get pods

# Port forward
kubectl port-forward deployment/<n> <local>:<remote>

# Connect to pod
kubectl -it exec <pod-name> -c <container-name> -- bash

# View logs
kubectl logs <pod-name>

# Switch contexts
kubectx

# Update services
./infrastructure/local/create_yaml_files_from_templates.sh ENV_FILE
./infrastructure/local/update_service.sh ENV_FILE
```

---

_Last updated: December 2025_
