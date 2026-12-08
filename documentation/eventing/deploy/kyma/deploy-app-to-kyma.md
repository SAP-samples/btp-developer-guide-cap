# Deploy and Run the Application on Kyma with SAP S/4HANA Cloud Backend

## Usage Scenario

Deploy the project to Kyma runtime using Helm configurations. See [Helm](https://helm.sh/).

## Prepare for Production

1. Navigate to `package.json` file in the root folder of your application.

2. Add `"@sap/xb-msg-amqp-v100": "^0"` to the **dependencies** section of `package.json` file.

3. Execute the following command to install the dependencies:

    ```sh
    npm i
    ```

4. Configure Event Mesh provisioning parameters directly in `chart/values.yaml`. A separate `event-mesh.json` file and a second manual Helm upgrade are not required for this deployment.

## Configure the Build

To transform source code into container images, CAP uses [Cloud Native Buildpacks](https://buildpacks.io/) configured via a `containerize.yaml` file.

For more information, see [About Cloud Native Buildpacks](https://cap.cloud.sap/docs/guides/deployment/deploy-to-kyma?impl-variant=node#about-cloud-native-buildpacks).

Log in to your container registry:

```sh
docker login docker.io -u <your-user>
```

**Before You Begin**

If you're using any device with a non-x86 processor (e.g. MacBook M1/M2), you need to instruct Docker to use x86 images by setting the **DOCKER_DEFAULT_PLATFORM** environment variable: *export DOCKER_DEFAULT_PLATFORM=linux/amd64*.
See [Environment variables](https://docs.docker.com/engine/reference/commandline/cli/#environment-variables).

1. Do the productive build for your application, which writes into the `gen` folder:

    ```sh
    cds build --production
    ```

2. Configure `containerize.yaml` at the root of your project:

    ```yaml
    _schema-version: '1.0'
    repository: <your-dockerhub-username>
    tag: <image-version>
    modules:
      - name: incident-management-srv
        build-parameters:
          buildpack:
            type: nodejs
            builder: builder-jammy-base
            path: gen/srv
            env:
              BP_NODE_RUN_SCRIPTS: ""
      - name: incident-management-hana-deployer
        build-parameters:
          buildpack:
            type: nodejs
            builder: builder-jammy-base
            path: gen/db
            env:
              BP_NODE_RUN_SCRIPTS: ""
      - name: incident-management-html5-deployer
        build-parameters:
          buildpack:
            type: sapse/application-content-deployer-buildpack:1.5.0
            builder: builder-jammy-base
            path: .deploy/html5-deployer
    ```

**Info**
The `cds up` command builds images using the [Paketo Jammy Base Builder](https://github.com/paketo-buildpacks/builder-jammy-base), which contains the build result from the configured `path` and the required npm packages.

## Configuration to Use SAP S/4HANA Cloud System

> This section is relevant only if you are going to use SAP S/4HANA Cloud system as your remote service.

1. Navigate to `chart/Chart.yaml` file from the project root folder.

2. Add the following code snippet to `Chart.yaml` to create an SAP S/4HANA Cloud extensibility service instance with messaging plan:

    ```yaml
    - name: service-instance
      alias: s4-hana-cloud-messaging
      version: ">0.0.0"
    ```

3. Add the provisioning parameters for `s4-hana-cloud-messaging` to `chart/values.yaml`:

    ```yaml
    s4-hana-cloud-messaging:
      serviceOfferingName: s4-hana-cloud
      servicePlanName: messaging
      parameters:
        emClientId: <your-em-client-id>
        systemName: <your-s4-system-name>
    ```

4. Add the `api-access` service instance dependency to `chart/Chart.yaml`:

    ```yaml
    - name: service-instance
      alias: s4-hana-cloud
      version: ">0.0.0"
    ```

    Configure the corresponding `s4-hana-cloud` entry in `chart/values.yaml` using the complete provisioning parameters from `bupa.json`, as described in the Remote Service Integration tutorial. Supply sensitive credentials securely.

> **Note:** The full single-command provisioning path for SAP S/4HANA Cloud Extensibility still requires separate validation.

## Eventing Configuration

1. Add a configuration to create an SAP Event Mesh service instance in `values.yaml`:

  ```yaml
  event-mesh:
    serviceOfferingName: enterprise-messaging
    servicePlanName: default
    parameters:
      emname: <em-client-name>
      namespace: default/<your-namespace>/1
      version: "1.1.0"
      options:
        management: true
        messagingrest: true
        messaging: true
      rules:
        topicRules:
          publishFilter:
            - "${namespace}/*"
          subscribeFilter:
            - "*"
        queueRules:
          publishFilter:
            - "${namespace}/*"
          subscribeFilter:
            - "${namespace}/*"
      authorities:
        - "$ACCEPT_GRANTED_AUTHORITIES"
  ```

  > **Note:** The `emname` parameter specifies the SAP Event Mesh client name and must be unique within the subaccount.

2. Find `srv/bindings` in `values.yaml` and add the SAP Event Mesh instance:

  ```yaml
  srv:
    bindings:
      messaging:
        serviceInstanceName: event-mesh
  ```

3. Add the following configuration to `chart/Chart.yaml` for SAP Event Mesh instance creation:

  ```yaml
  - name: service-instance
    alias: event-mesh
    version: ">0.0.0"
  ```

For more information about Helm and CAP, see [About CAP Helm chart](https://cap.cloud.sap/docs/guides/deployment/deploy-to-kyma?impl-variant=node#about-cap-helm).

## Deploy Helm Chart

Once all configurations are done, configure access to your container images and deploy.

### Configure Access to Your Container Images

Add your container image settings to your `chart/values.yaml`:

> **Note:** The `global.image.registry` field must be a valid registry domain (e.g. `docker.io`). A bare Docker Hub username is not valid and will cause `cds up` to fail with a registry validation error. The Helm template assembles the full image reference as `{registry}/{repository}:{tag}`.

```yaml
global:
  domain: <your-kyma-cluster-domain>
  imagePullSecret:
    name: <image-pull-secret-name>
  image:
    registry: docker.io
    tag: <image-version>
srv:
  image:
    repository: <your-dockerhub-username>/incident-management-srv
hana-deployer:
  image:
    repository: <your-dockerhub-username>/incident-management-hana-deployer
html5-apps-deployer:
  image:
    repository: <your-dockerhub-username>/incident-management-html5-deployer
```

Before running the deployment, verify that the image pull secret exists in the deployment namespace:

```sh
kubectl get secret <image-pull-secret-name> -n <your-namespace>
```

The Secret must exist in the deployment namespace and contain valid Docker Hub credentials.

## Deploy CAP Helm Chart

1. Log in to your Kyma cluster and ensure that the required service entitlements, container images, and registry credentials are available.

2. Choose the deployment procedure based on your integration scenario.

### a. Deploy the Incident Management Application with SAP S/4HANA Cloud

Before deployment, configure the following service instances in `chart/Chart.yaml` and provide their required provisioning parameters through the Helm chart configuration:

- SAP S/4HANA Cloud Extensibility – `api-access`
- SAP S/4HANA Cloud Extensibility – `messaging`
- SAP Event Mesh – `default`

The SAP Event Mesh parameters are configured directly in `chart/values.yaml`. The S/4HANA Cloud service instances must also have their required configuration available during the initial installation, rather than relying on a later manual Helm upgrade.

Run:

```sh
cds up --to k8s --namespace <your-namespace>
```

The intended single-command deployment provisions the configured services and deploys the CAP application through Helm.

> **Note:** Single-command provisioning of the SAP S/4HANA Cloud Extensibility `api-access` and `messaging` instances still requires separate validation. Do not omit their provisioning parameters. Sensitive credentials must be supplied securely.

### b. Deploy the Incident Management Application with Mock Server / SAP Event Mesh

Configure the SAP Event Mesh service instance directly in `chart/values.yaml` and retain the `event-mesh` dependency in `chart/Chart.yaml`.

Ensure the CAP application includes the following service binding:

```yaml
srv:
  bindings:
    messaging:
      serviceInstanceName: event-mesh
```

Run:

```sh
cds up --to k8s --namespace <your-namespace>
```

The mock Business Partner service, when used, must be configured and run separately.

### Deployment Result

The application is deployed to the specified Kubernetes namespace. Ensure that the namespace exists and is configured before deployment.

Verify the deployment:

```sh
helm status incident-management -n <your-namespace>

kubectl get serviceinstances -n <your-namespace>

kubectl get servicebindings -n <your-namespace>

kubectl get pods,jobs -n <your-namespace>
```

For SAP Event Mesh, verify that the ServiceInstance and ServiceBinding have `READY=True`.

The outcome of installation will look something like this:

![deployed app](../images/deployedapp.png)

Before accessing the Incident Management application, assign the appropriate application roles to your SAP user. The **support** role is required to access `ProcessorService`. Without this role, requests to `/odata/v4/processor/` return `HTTP 403 Forbidden` and the application may display a blank page. Sign out and sign back in after assigning the role.

As a next step, to access the application in launchpad, proceed to [Integrate with SAP Build Workzone](https://developers.sap.com/tutorials/integrate-with-work-zone.html).
