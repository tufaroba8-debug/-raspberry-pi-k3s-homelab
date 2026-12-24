# Reference examples

These files illustrate Kubernetes configuration concepts relevant to the lab. They were created for the repository and **are not exports of the original cluster**.

`namespace.example.yaml` is a small example namespace manifest. Inspect it before use. It creates a namespace named `homelab-demo` when applied to an authorized cluster; it does not deploy any workloads.

A client-side dry run can preview the proposed object without creating the namespace:

```sh
kubectl apply --dry-run=client -f examples/namespace.example.yaml
```

Use the intended Kubernetes context and appropriate permissions. Do not apply examples blindly to any live cluster.
