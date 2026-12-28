# env0 Agent - Helm Chart
This is a Helm Chart for installing env0 agent on your Kubernetes cluster.  

## Prerequisites
- A Kubernetes cluster with autoscaler. You may use our `prerequisites` stack to deploy an EKS based solution to your AWS account, or setup your own compatible cluster elsewhere.  
- A Kubernetes `StorageClass` named `env0-state-sc` that supports [Dynamic Provisioning](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#dynamic) and [`ReadWriteMany` access mode](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes). This is where env0 stores your terraform state files.
  - NOTE: that if you are using our state encryption feature, you don't need to provide a `StorageClass` as we will use `env0StateEncryptionKey` (provided in the `values.yaml`) to encrypt your state and store it on a remote storage. It must be base64 encoded - see [Secret values](#secret-values).
- A dedicated `values.yaml` file provided to you by env0 - this file holds your key and secret to integrate your agent with env0.  
  Please see our [Business tier pricing](https://www.env0.com/pricing) and contact us to obtain the file for your agent.    
  
## Secret values

Credentials and keys in `values.yaml` are written into a Kubernetes `Secret` under `data:`, which
Kubernetes base64-decodes before handing the values to the agent. **Every one of them must therefore
be supplied base64 encoded**, whether or not its name ends in `Encoded`:

```bash
printf '%s' 'my-state-passphrase' | base64 -w0
```

Two things to watch for:

- The docker agent takes `ENV0_STATE_ENCRYPTION_KEY` as a plain environment variable. The same key
  in `values.yaml` must be encoded, so the two installation methods do not take the same string.
- Encode the key *as text*. If env0 gave you a generated key that is already a base64 or hex string,
  encode that string - not the bytes behind it. A value that decodes to raw bytes cannot be passed to
  a container as an environment variable, and the agent will fail to start.

The chart rejects values that break either rule at install time, naming the value at fault.

`agentAccessToken` is the exception: the chart encodes it for you, so supply it as-is.

## The state volume claim

Unless you set a state encryption key, the chart creates the `env0-state-volume-claim` PersistentVolumeClaim. It holds
working directory archives, and Terraform state for environments without a remote backend.

The claim has the `helm.sh/resource-policy: keep` annotation. Helm leaves it in the cluster when you uninstall the
chart, or when you upgrade to values that no longer use it.

- The upgrade does not copy its contents to the new storage. Migrate your state before you switch storage.
- The annotation protects the claim only after an install or upgrade has applied it. Upgrade the chart first, and change
  the storage settings in a later upgrade.
- While the claim exists, installing the chart in the same namespace under another release name fails. Use the same
  release name, or delete the claim.
- A reinstall reuses the claim. It fails if you set another storage class or volume, or a smaller size, until you delete
  the claim.
- With Helm 3, `helm rollback` from a revision without the claim to a revision with it fails while the claim exists.
  Run `helm upgrade` with the old values instead.
- To delete it, once you no longer need its contents:

```bash
kubectl delete pvc env0-state-volume-claim --namespace <namespace>
```

## Installation

Follow [this guide](https://docs.env0.com/docs/self-hosted-kubernetes-agent#installation) for more information on how to install env0's chart.

## Changelog
Can be found in both `CHANGELOG.md` file and in a release description.

-----

For more information, please refer to the [env0 official docs](https://docs.env0.com/docs/self-hosted-kubernetes-agent).
