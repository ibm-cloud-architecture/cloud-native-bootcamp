---
tags:
  - Lab
  - Intermediate
  - Storage
  - OpenShift
  - Kubernetes
---

# Persistent Storage Lab

<span class="lab-badge">30 min</span> <span class="lab-badge">Intermediate</span>

In this lab you'll dynamically provision persistent storage using a PersistentVolumeClaim (PVC), attach it to a PostgreSQL database Pod, insert data, and prove that the data survives Pod deletion and restart.

This lab uses a **tutorial reference** format. Each step gives you a goal. **You build the manifests and commands yourself** by adapting the examples in the tutorials below to this lab. When the tutorials don't cover something, the step gives you the command and explains what it does.

## Tutorial references

| Tutorial | Concepts it covers |
| --- | --- |
| [Projects/Namespaces](../../../openshift/core-concepts/namespaces-projects/index.md) | Creating and switching projects, deleting a project |
| [PersistentVolumes and Claims](../../../openshift/state-persistence/pv-pvc.md) | Dynamic provisioning, PersistentVolumeClaim YAML structure, mounting a PVC into a Pod |
| [Container Configuration](../../../openshift/configuration/index.md) | Configuring environment variables |
| [Pod Basics](../../../openshift/pods/index.md) | Applying manifests, listing pods, running commands inside a pod with `oc exec`, deleting pods |

!!! tip "Keep the tutorials open"
    Open [PersistentVolumes and Claims](../../../openshift/state-persistence/pv-pvc.md) in a second tab before you start. Omitting `storageClassName` causes the cluster's default StorageClass to dynamically provision the volume for your claim.

## Prerequisites

- You're logged in to an OpenShift cluster with `oc` (or an upstream Kubernetes cluster with `kubectl`). See [Lab Environments](../../../lab-environments.md).
- A terminal and a text editor.

## Part 1: Create a project and check storage classes

1. Create a new project named `lab5` and switch to it.
    - **Hint:** create `lab5` instead of `dev`.
    - **Check:** `oc project` shows `Using project "lab5"`.

2. Verify that a default StorageClass is available in the cluster.
    - **Hint:** the tutorials don't cover listing storage classes, so use this command:

    ```bash
    oc get storageclass
    ```

    - **Check:** one StorageClass is marked `(default)`.

## Part 2: Create a PersistentVolumeClaim

3. Write a PersistentVolumeClaim manifest named `postgresql-pvc.yaml` requesting `1Gi` of storage with `ReadWriteOnce` access mode.
    - **Check:** your `postgresql-pvc.yaml` defines `kind: PersistentVolumeClaim`, `name: postgresql-pvc`, `accessModes: ["ReadWriteOnce"]`, and `resources.requests.storage: 1Gi`.

4. Apply `postgresql-pvc.yaml` to create the claim.
    - **Check:** `oc get pvc postgresql-pvc` lists the PVC (it may show `Pending` or `Bound` depending on whether the StorageClass uses `WaitForFirstConsumer`).

## Part 3: Deploy PostgreSQL with persistent storage

5. Create a Pod manifest named `postgresql-pod.yaml` running `quay.io/sclorg/postgresql-16-c9s` that mounts `postgresql-pvc` at `/var/lib/pgsql/data`.
    - Configure the Pod with:
        - `metadata.name: postgresql-pod` and `metadata.labels.app: postgresql`
        - Container name `postgresql`, image `quay.io/sclorg/postgresql-16-c9s`, `containerPort: 5432`
        - Environment variables `POSTGRESQL_USER: rebel`, `POSTGRESQL_PASSWORD: password`, and `POSTGRESQL_DATABASE: deathstar`
        - Volume referencing claim `postgresql-pvc` mounted at `/var/lib/pgsql/data`
    - **Check:** your manifest mounts the volume at `/var/lib/pgsql/data` and configures all three PostgreSQL environment variables.

6. Apply `postgresql-pod.yaml` and verify that the Pod is `Running` and the PVC is `Bound`.
    - **Check:** `oc get pvc,pod` shows `persistentvolumeclaim/postgresql-pvc` with status `Bound` and `pod/postgresql-pod` with status `Running`.

## Part 4: Test data persistence across Pod restarts

7. Write a record to the PostgreSQL database inside the running Pod.
    - **Hint:** the tutorials don't cover running `psql` inside a pod, so use this command:

    ```bash
    oc exec postgresql-pod -- psql -d deathstar -c "CREATE TABLE plans (weakness text); INSERT INTO plans VALUES ('thermal exhaust port');"
    ```

    - **Check:** output shows `CREATE TABLE` and `INSERT 0 1`.

8. Delete `postgresql-pod`, recreate it, and verify that the database table and data persisted.
    - **Hint:** the tutorials don't cover waiting for a pod to be ready, so use this command sequence:

    ```bash
    oc delete pod postgresql-pod
    oc apply -f postgresql-pod.yaml
    oc wait --for=condition=Ready pod/postgresql-pod --timeout=120s
    oc exec postgresql-pod -- psql -d deathstar -c "SELECT * FROM plans;"
    ```

    ```text title="Expected output"
          weakness
    ----------------------
     thermal exhaust port
    (1 row)
    ```

    - **Check:** `SELECT * FROM plans;` returns `thermal exhaust port`, proving the data survived Pod deletion.

## Cleanup

Delete the `lab5` project and all resources created in this lab:

```bash
oc delete project lab5
```

| Part | What it does |
| --- | --- |
| `oc delete project lab5` | Deletes the `lab5` project, PVC, and Pod |

## What you learned

- [x] Requesting storage dynamically with a PersistentVolumeClaim
- [x] Attaching a PersistentVolumeClaim to a container volume mount
- [x] Verifying data survival across container and Pod deletion cycles
- [x] Configuring database credentials via container environment variables
