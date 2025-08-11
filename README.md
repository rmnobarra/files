*TriggerAuthentication:*

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: datadog-api-creds
  namespace: default
type: Opaque
stringData:
  apiKey: <DD_API_KEY>
  appKey: <DD_APP_KEY>
  datadogSite: datadoghq.com   # ou us5.datadoghq.com / datadoghq.eu etc.
```

*ScaledObject*

```yaml
apiVersion: keda.sh/v1alpha1
kind: TriggerAuthentication
metadata:
  name: datadog-rest-auth
  namespace: default
spec:
  secretTargetRef:
    - parameter: apiKey
      name: datadog-api-creds
      key: apiKey
    - parameter: appKey
      name: datadog-api-creds
      key: appKey
    - parameter: datadogSite
      name: datadog-api-creds
      key: datadogSite
---
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: useless-box-dd
  namespace: default
spec:
  scaleTargetRef:
    name: useless-box                 # seu Deployment
  minReplicaCount: 2
  maxReplicaCount: 20
  pollingInterval: 30                 # seg
  cooldownPeriod: 300
  triggers:
    - type: datadog
      metricType: Average             # média por Pod (equivalente ao AverageValue)
      metadata:
        useClusterAgentProxy: "false" # REST direto no Datadog
        # Query Datadog que retorna RPS total do seu serviço/deployment
        # Ajuste tags conforme suas séries (service/env/kube_deployment, etc.)
        query: "sum:trace.fastapi.request.hits{kube_namespace:default,kube_deployment:useless-box}.rollup(30)"
        queryValue: "10"              # alvo por Pod (Average)
        age: "120"                    # janela de consulta (s)
        lastAvailablePointOffset: "1" # evita usar o ponto 'agora' se atrasar o rollup
      authenticationRef:
        name: datadog-rest-auth
```