Same process with the `containers/crc-cluster-kube-controller-manager-operator` and commit is `0ff7a816f904ed9976dbf152ffe6ec733ca981f0`

From 4.15 onwards the images might change for RHEL-9 base so the branches going to shift to `rhoas-4.15-rhel-9`

```bash
rhpkg clone containers/crc-cluster-kube-apiserver-operator
cd crc-cluster-kube-apiserver-operator/
git remote add upstream https://pkgs.devel.redhat.com/git/containers/ose-cluster-kube-apiserver-operator
git fetch upstream rhaos-4.14-rhel-8 --no-tags
git checkout -b rhaos-4.14-rhel-8 upstream/rhaos-4.14-rhel-8

# This commit contain the patch which have 1 year of validity
git show e9ad1b62286a3481491fc164180fad07b0b9534f
git cherry-pick e9ad1b62286a3481491fc164180fad07b0b9534f
git push origin HEAD
```