### Removed
- The `h200-mixed` MIG layout. Its profile counts were all zero and one of its profiles
  was named for GH200, so mig-parted rejected it and `nvidia.com/mig.config.state` became
  `failed`. The operator labels only nodes that have no `nvidia.com/mig.config` label, so
  a node already labeled `h200-mixed` keeps that label after the upgrade and stays
  `failed`. Relabel such nodes with a layout from `default-mig-parted-config`, for
  example `kubectl label node <node> nvidia.com/mig.config=all-disabled --overwrite`, or
  `all-balanced` for two 1g.18gb, one 2g.35gb and one 3g.71gb on H200. For layouts of
  your own, bring a ConfigMap through `migManager.config`.

### Fixed
- `catalogs/cluster_base/gpu_operator` no longer points the MIG manager at
  `custom-mig-parted-config`, a ConfigMap it rendered only when `gpu-operator.enabled`
  was set, which no default does, and then only into the `gpu-operator` namespace. The
  MIG manager waited in Init without it. It now reads the operator's own
  `default-mig-parted-config`, which carries NVIDIA's layouts for every supported GPU.
