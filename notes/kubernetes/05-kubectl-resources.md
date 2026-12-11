# helpful kubectl api resouces
- `kubectl apply -f <file.yaml>` => apply changes in place (`rollingUpdates`) or new chnages
- `kubectl explain <object_type_and_fields:statefulsets.spec.selector|service.metadata>`
- `kubectl get <object> -n <namespace> -l <selector_label>`