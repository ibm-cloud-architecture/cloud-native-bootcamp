---
tags:
  - Lab
  - Beginner
  - Pods
  - OpenShift
  - Kubernetes
---

# Pod Creation Lab

<span class="lab-badge">15 min</span> <span class="lab-badge">Beginner</span>

In this lab you'll write a Pod manifest, configure labels, container ports, commands, and arguments, deploy it to an OpenShift project, and verify it serves traffic.

This lab uses a **tutorial reference** format. Each step gives you a goal. **You build the manifest and commands yourself** by adapting the examples in the tutorials below to this lab. When the tutorials don't cover something, the step gives you the command and explains what it does.

## Tutorial references

| Tutorial | Concepts it covers |
| --- | --- |
| [Pod Basics](../../../openshift/pods/index.md) | The basic Pod skeleton (`apiVersion`, `kind`, `metadata.name`), creating a Pod with `oc apply -f`, listing Pods, and describing a Pod |
| [Projects/Namespaces](../../../openshift/core-concepts/namespaces-projects/index.md) | Creating and switching projects, and setting `metadata.namespace` |
| [Labels & Selectors](../../../openshift/pods/tagging/index.md) | Adding `metadata.labels` |
| [Container Configuration](../../../openshift/configuration/index.md) | Container `ports` and `containerPort`, and overriding the entrypoint with `command` and `args` |
| [Debugging Applications](../../../openshift/pods/troubleshooting/index.md) | Port forwarding |

!!! tip "Keep the tutorials open"
    Open [Pod Basics](../../../openshift/pods/index.md) and [Container Configuration](../../../openshift/configuration/index.md) in a second tab before you start. This lab creates a Pod named `yoda-service` with image `quay.io/nginx/nginx-unprivileged:1.29` where the tutorials use `myapp-pod` and `busybox`.

## Prerequisites

- You're logged in to an OpenShift cluster with `oc` (or an upstream Kubernetes cluster with `kubectl`). See [Lab Environments](../../../lab-environments.md).
- A terminal and a text editor.

## Part 1: Create a project

1. Create a new project (namespace) named `web` and switch to it.
    - **Hint:** create a project named `web` instead of `dev`.
    - **Check:** `oc project` shows `Using project "web"`.

## Part 2: Write the Pod manifest

Create a file named `yoda-service-pod.yaml` in your working directory. You will assemble the manifest using the requirements below.

2. Define the Pod metadata with name `yoda-service`, namespace `web`, and label `app: yoda`.
    - **Check:** your manifest defines `kind: Pod` with `name: yoda-service`, `namespace: web`, and `labels.app: yoda`.

3. Define a container named `nginx` using the image `quay.io/nginx/nginx-unprivileged:1.29`, exposing container port `8080`.
    - **Check:** your container spec includes `image: quay.io/nginx/nginx-unprivileged:1.29` and `containerPort: 8080`.

4. Override the container entrypoint and command to run `nginx` with arguments `-g` and `daemon off;` so it runs in the foreground.
    - **Hint:** `command` overrides the Dockerfile `ENTRYPOINT` and `args` overrides the Dockerfile `CMD`.
    - **Check:** your container spec includes `command: ["nginx"]` and `args: ["-g", "daemon off;"]`.

!!! info "Why port 8080 and not 80?"
    OpenShift runs containers as a random, non-root user, and non-root processes can't bind to privileged ports below 1024. OpenShift-friendly images, such as `nginx-unprivileged` or Red Hat UBI images, listen on an unprivileged high port such as 8080 instead.

## Part 3: Deploy and verify the Pod

5. Create the Pod in your cluster from `yoda-service-pod.yaml`.
    - **Check:** the command outputs `pod/yoda-service created`.

6. Verify that the Pod reaches the `Running` state and all containers are ready (`1/1`).
    - **Check:** `oc get pods -n web` shows `yoda-service` with status `Running` and `1/1` ready.

7. Forward local port `8080` to the Pod and verify NGINX serves its welcome page.
    - **Hint:** the tutorials show port forwarding to a service. They don't cover port forwarding directly to a Pod, so run this command in one terminal:

    ```bash
    oc port-forward pod/yoda-service 8080:8080 -n web
    ```

    | Part | What it does |
    | --- | --- |
    | `oc port-forward pod/yoda-service` | Forwards traffic from your local machine to the `yoda-service` Pod |
    | `8080:8080` | Maps local port 8080 to container port 8080 |
    | `-n web` | Directs the command to the `web` project |

    In a second terminal, send an HTTP request:

    ```bash
    curl -s localhost:8080 | grep "<title>"
    ```

    ```text title="Expected output"
    <title>Welcome to nginx!</title>
    ```

    - **Check:** `curl` returns `<title>Welcome to nginx!</title>`.

## Cleanup

Delete the `web` project to remove all resources created in this lab. The tutorials don't cover project deletion, so use this command:

```bash
oc delete project web
```

| Part | What it does |
| --- | --- |
| `oc delete project web` | Deletes the `web` project and all resources inside it |

## What you learned

- [x] Creating and managing OpenShift projects
- [x] Writing a Pod manifest with custom labels, container ports, commands, and arguments
- [x] Deploying and inspecting Pods using the `oc` CLI
- [x] Verifying containerized services using port forwarding
