Same process with the `containers/crc-cluster-kube-controller-manager-operator`

```bash
rhpkg clone containers/crc-cluster-kube-apiserver-operator
cd crc-cluster-kube-apiserver-operator/
git remote add upstream git://pkgs.devel.redhat.com/containers/ose-cluster-kube-apiserver-operator
git fetch upstream rhaos-4.12-rhel-8 --no-tags
git checkout -b rhaos-4.12-rhel-8 upstream/rhaos-4.12-rhel-8

# This commit contain the patch which have 1 year of validity
git show 3f9074f4e774c9c3eb39a0b2e0680a6231c8215f
git cherry-pick 3f9074f4e774c9c3eb39a0b2e0680a6231c8215f
git push origin HEAD
```