
## setup the cluster via eksctl

- Configure cluster from dry run

```bash
eksctl create cluster  --dry-run > config.yaml
```

- Create cluster, nodegroups, service account and EBS-CSI-Driver

```bash
eksctl create cluster -f eksctl-config.yaml
eksctl utils associate-iam-oidc-provider --cluster=architek --approve
eksctl create iamserviceaccount --name ebs-csi-sa --namespace kube-system --cluster architek --role-name EKS_EBS_CSI_DriverRole --role-only --attach-policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy --approve
eksctl create addon --cluster architek --name aws-ebs-csi-driver --version latest  --service-account-role-arn  arn:aws:iam::517819573047:role/EKS_EBS_CSI_DriverRole --force

```

- Clean up all resources

```bash
eksctl delete cluster --name=architek 
```