---
title: Add apps to your Kubernetes cluster
description: Install apps on a Civo Kubernetes cluster yourself with Helm, or use Marketplace apps through the Civo CLI.
sidebar_label: Add apps to a cluster
---

<head>
  <title>Add Apps to a Civo Kubernetes Cluster | Civo Documentation</title>
</head>

## Overview

From 18 January 2027, you cannot add or manage Marketplace apps in the Civo dashboard. Apps that are already installed on your clusters continue to run, and you can still see them on the **Installed apps** tab of the cluster.

You can add apps in two ways:

| | Install the app yourself (recommended) | Marketplace app with the Civo CLI |
|---|---|---|
| Version | You choose, including the latest release | Fixed version chosen by Civo |
| Settings | Any setting that the app supports | A few preset plans |
| Updates | When you choose | Civo does not update the app |
| Best for | Production clusters, and apps that you keep | Quick trials |

## Install an app yourself (recommended)

Most apps publish a Helm chart. With Helm, you choose the version and the settings, and you can update the app when a new release is available.

### Before you start

You need:

- The [Civo CLI](../overview/civo-cli.md), to connect to your cluster
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- [Helm](https://helm.sh/docs/intro/install/)

### 1. Connect to your cluster

Save the _kubeconfig_ of the cluster. The command merges it into your current _kubeconfig_ file and switches the current context to the cluster:

```bash
civo kubernetes config my-cluster --save
```

### 2. Install the app with your own settings

Find the Helm repository and the settings of the app in its documentation. Then run:

```bash
helm repo add <repo-name> <repo-url>
helm repo update
helm install <release-name> <repo-name>/<chart> --namespace <namespace> --create-namespace -f my-values.yaml
```

### 3. Update the app

```bash
helm repo update
helm upgrade <release-name> <repo-name>/<chart> --namespace <namespace> -f my-values.yaml
```

:::note
If the app is already installed from the Marketplace, remove it first so that you do not have two copies. See [Remove a Marketplace app](#remove-a-marketplace-app).
:::

## Use Marketplace apps with the Civo CLI

To try an app quickly, you can add Marketplace apps with the Civo CLI.

### Before you start

Save an API key. The CLI asks for a name for the key, then for the key:

```bash
civo apikey save
```

Then select the region of your cluster:

```bash
civo region ls
civo region use LON1
```

You can also add `--region` to a single command.

### See which apps are available

```bash
civo kubernetes applications ls
```

Use the app names exactly as this command shows them. The names are case-sensitive.

### Add an app to an existing cluster

```bash
civo kubernetes applications add longhorn --cluster=my-cluster
```

Some apps, such as databases, have plans. To choose a plan, add it after the app name:

```bash
civo kubernetes applications add "mariadb:10GB" --cluster=my-cluster
```

If you do not give a plan, the CLI uses the first plan of the app.

### Add apps when you create a cluster

```bash
civo kubernetes create my-cluster --applications=redis,linkerd --wait
```

To leave out an app that is installed by default:

```bash
civo kubernetes create my-cluster --remove-applications=traefik2-nodeport --wait
```

### See the apps on a cluster

```bash
civo kubernetes show my-cluster
civo kubernetes applications show traefik2-nodeport my-cluster
```

The first command lists the installed apps. The second command shows the post-install instructions of one app.

### Remove a Marketplace app

The CLI downloads the uninstall script of the app and runs the script on your computer against the cluster. Thus you need `bash` and `kubectl`, and for some apps Helm.

:::warning
The command does not ask for confirmation. It removes the app from the cluster immediately.
:::

```bash
civo kubernetes applications remove longhorn --cluster=my-cluster
```

If the command is successful, it shows no output, and `civo kubernetes show my-cluster` no longer lists the app.

Some uninstall scripts leave resources on the cluster. For example, the script for `traefik2-nodeport` keeps the Traefik custom resource definitions. If an app has no uninstall script, the command shows an error and the app stays in the list.

## Get help

Each command has built-in help:

```bash
civo kubernetes applications --help
helm --help
```

If you need help with your cluster, [contact support](https://www.civo.com/contact).
