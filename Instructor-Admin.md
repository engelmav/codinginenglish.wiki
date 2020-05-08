# Setup

While we await web interface for class and session creation, forward a kube port to your local machine .

```
k port-forward service/cie-api 8081:80
```

From here you can use one or two post requests to create your class and or session.