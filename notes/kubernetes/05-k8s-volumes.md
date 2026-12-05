# Volumes

## Types
- Ephemeral
- Persistent


At pod level, persistinng data is done at `spec.volumes` or `template.spec.volumes` (at deployment level). At this level, the list of volumes (storage) can be of different types:
- configMap
- persistentVolumeClaim
- hostpath
- AWS EBS or any other cloud storage service for servers

## Persistent Volumes

- `VolumeClaimTemplate VCT`
    -
    `VCT` is a type of persistent volume exclusive to stateFulSets' spec. It attaches one `Persistent Volume Claims` to one pod of stateful applications instead of shared volumes to avoid/limit data corruption.
