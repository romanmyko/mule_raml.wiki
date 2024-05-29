1. Create file name : 
```
prod-properties.yaml
dev-properties.yaml
test-properties.yaml
```
2. In Run buthon 
-run configurations
  -mule applications add arguments

```
-M-Denv=dev
```
3. In Global Elements add Configuration propertis
```
${env}-properties.yaml
``` 