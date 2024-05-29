1. Create the following file names: 
```
prod-properties.yaml
dev-properties.yaml
test-properties.yaml
```
2. In the Run buthon 
-Go to Run Configurations
  - Under mule applications , add arguments

```
-M-Denv=dev
```
3. In Global Elements add Configuration propertis
```
${env}-properties.yaml
``` 