# K8s objects' config file breakdown

```yaml
apiVersion: ...   # which version of the K8s API
kind: ...         # what type of object
metadata: ...     # WHO it is
spec: ...         # WHAT you want

```

- `metatdata`
    -
    

- `spec`
    -
    - `selector`
    - `replicas`
    - `template` (blueprint of what should be created when a pod needs to be scaled)
        - metadata
        - spec
