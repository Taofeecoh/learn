# Volumes

## Types
- Ephemeral
- Persistent


At pod level, persistinng data is done at `spec.volumes` or `template.spec.volumes` (at deployment level). At this level, the list of volumes (storage) can be of different types:
- configMap
- persistentVolumeClaim
- hostpath
- AWS EBS (deprecated) or any other cloud storage service for servers

## Persistent Volumes

Some attributes of persistent volumes:

- The specification is immutable. To change a spec definition of PV requires recreating the `pv` when no claim is attached to it.
- A pod using a volume claim with access mode of `ReadWriteOnce, RWO` will not get its data if it's recreated to a node other than when it was first deployed.

- `VolumeClaimTemplate VCT`
    -
    `VCT` is a type of persistent volume claim exclusive to stateFulSets' spec. It attaches one `Persistent Volume Claims` to one pod of stateful applications instead of shared volumes to avoid/limit data corruption.

- `persistentVolumeClaim PVC`
    -
    `PVC` is a volume claim attached to deployment object specifications.