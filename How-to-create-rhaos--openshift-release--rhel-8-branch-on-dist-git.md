Same process with the `containers/crc-cluster-kube-controller-manager-operator` and commit is `bdc925078f3675b5fde3b24bf2c587ea373f6de4`

From 4.16 onwards the images might change for RHEL-9 base so the branches going to shift to `rhoas-4.16-rhel-9`

```bash
rhpkg clone containers/crc-cluster-kube-apiserver-operator
cd crc-cluster-kube-apiserver-operator/
git remote add upstream https://pkgs.devel.redhat.com/git/containers/ose-cluster-kube-apiserver-operator
git fetch upstream rhaos-4.16-rhel-9 --no-tags
git checkout -b rhaos-4.16-rhel-9 upstream/rhaos-4.16-rhel-9

# This commit contain the patch which have 1 year of validity
git show 926e0f0baa21d12455f6ad88f57075812e11ffe3
git cherry-pick 926e0f0baa21d12455f6ad88f57075812e11ffe3
git push origin HEAD
```