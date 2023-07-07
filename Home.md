Welcome to the multi-tenancy-gitops-apps wiki!

`ace/environments/base/integrationServer/create-customer-details-rest.yaml`


```
apiVersion: appconnect.ibm.com/v1beta1
kind: IntegrationServer
metadata:
  name: create-customer-details-rest
spec:
  designerFlowsOperationMode: disabled
  license:
    accept: true
    license: L-KSBM-C37J2R
    use: CloudPakForIntegrationNonProduction
  replicas: 1
  router:
    timeout: 120s
  service:
    endpointType: http
  useCommonServices: true
  version: 12.0.1.0-r3
  adminServerSecure: true
  pod:
    containers:
      runtime:
        image: image-registry.openshift-image-registry.svc:5000/ci/create-customer-details-rest:777bacf6823b7dcb554506991f723fbf80470ee8
        imagePullPolicy: Always
  configurations:
    - create-customer-serverconf.yaml
    - create-customer-policy
```

`updated license and version of IntegrationServer ace/environments/base/integrationServer/create-customer-details-rest.yaml`

```
apiVersion: appconnect.ibm.com/v1beta1
kind: IntegrationServer
metadata:
  name: create-customer-details-rest
spec:
  designerFlowsOperationMode: disabled
  license:
    accept: true
    license: L-APEH-C9NCK6
    use: CloudPakForIntegrationNonProduction
  replicas: 1
  router:
    timeout: 120s
  service:
    endpointType: http
  useCommonServices: true
  version: '12.0.4.0-r2'
  adminServerSecure: true
  pod:
    containers:
      runtime:
        image: image-registry.openshift-image-registry.svc:5000/ci/create-customer-details-rest:a10cf5046d69fda3662332a88ca20eacd9c0d2c9
        imagePullPolicy: Always
  configurations:
    - create-customer-serverconf.yaml
    - create-customer-policy
```

`https://github.com/argocd-gitops-org/create-customer/blob/master/pipeline_properties.yaml`
```
integrationServer:
  baseImage: cp.icr.io/cp/appc/ace-server-prod@sha256:f9b2b5e385f462d60a3fedf2aa7366b3bc304e971c89fafe6425cf2949a472c6
  project:
    - createcustomer
    - createcustomerJava
  applicationName: createcustomerrestcallingws
  releaseName: create-customer-details-rest
  license:
    license: L-KSBM-C37J2R
    use: CloudPakForIntegrationNonProduction
  service:
    endpointType: http
  version: 12.0.1.0-r3
  configurations:
    serverconf:
      - create-customer-serverconf.yaml
    policyproject:
      - create-customer-policy

```

`https://github.com/argocd-gitops-org/ace-infra/blob/master/IntegrationServer.yaml`

```
apiVersion: appconnect.ibm.com/v1beta1
kind: IntegrationServer
metadata:
  name: ${NAME}
spec:
  designerFlowsOperationMode: disabled
  license:
    accept: true
    license: ${LICENSE}
    use: ${LICENSE_USE}
  replicas: 1
  router:
    timeout: 120s
  service:
    endpointType: ${SERVICE_ENDPOINT_TYPE}
  useCommonServices: true
  version: ${VERSION}
  adminServerSecure: true
  pod:
    containers:
      runtime:
        image: ${IMAGE}
        imagePullPolicy: Always
```