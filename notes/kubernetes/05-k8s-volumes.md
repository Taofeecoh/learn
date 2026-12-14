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

- `VolumeClaimTemplate VCT`
    -
    `VCT` is a type of persistent volume claim exclusive to stateFulSets' spec. It attaches one `Persistent Volume Claims` to one pod of stateful applications instead of shared volumes to avoid/limit data corruption.

- `persistentVolumeClaim PVC`
    -
    `PVC` is a volume claim attached to deployment object specifications.

<br>

Some observed behavior of persistent volumes in statefulset and deployment objects:

- The specification is immutable. To change a spec definition of PVC requires recreating the `pvc` when no claim is attached to it.
- A pod using a volume claim with access mode of `ReadWriteOnce, RWO` will not get its data if it's recreated to a node other than when it was first deployed.
- Inconsistent records across database instances deployed as `deployment` object. 
    - __Under the hood, it was because of how the volume was attached.__ 
    - __When the `volume claim template` spec of `statefulset` was not defined with the pods, and a single `PVC` object was used instead, the written data within the containers as well as the database instance could be accessed by other pods' containers. Although, `PVC's access modes` is another deciding factor.__

    <br>

    ![alt text](../../asset/kub1.png)
