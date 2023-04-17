# get charts
``` 
helm repo add longhorn https://charts.longhorn.io
```

# update
```
helm repo update
```
# install

```
helm upgrade -i longhorn longhorn/longhorn --namespace longhorn-system --create-namespace
```