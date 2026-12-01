Created the SC (not bound by namespace), PVC in a namesace different from the Deployment. The error below was encountered:

```txt
Events:
  Type     Reason            Age                 From               Message
  ----     ------            ----                ----               -------
  Warning  FailedScheduling  25m                 default-scheduler  0/1 nodes are available: persistentvolumeclaim "disecting-pvc" not found. not found
  Warning  FailedScheduling  5m3s (x4 over 20m)  default-scheduler  0/1 nodes are available: persistentvolumeclaim "disecting-pvc" not found. not found
```
