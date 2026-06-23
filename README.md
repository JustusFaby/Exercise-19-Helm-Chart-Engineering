# Helm Chart Engineering Exercise

## Project Overview
This project contains a reusable Helm chart for a generic Kubernetes application (using an Nginx container by default). The chart supports configuring replicas, resources (CPU/Memory), ConfigMaps, Secrets, Ingress, and Horizontal Pod Autoscaler (HPA).

## Demonstration
📺 **[Watch the Demo Video Here](https://drive.google.com/file/d/1_4dRDmjYjkANf1QLsqZzEybwXIXGir1t/view?usp=sharing)**

The video demonstrates:
- The complete folder structure of the Helm chart.
- Validation of the chart using `helm lint`.
- Template generation for the `dev` environment showing default configurations (1 replica, no HPA).
- Template generation for the `prod` environment showing conditional generation of the Horizontal Pod Autoscaler and adjusted resources.

## Folder Structure
```text
.
├── README.md
└── my-app/
    ├── Chart.yaml
    ├── values.yaml
    ├── values-dev.yaml
    ├── values-qa.yaml
    ├── values-prod.yaml
    └── templates/
        ├── _helpers.tpl
        ├── configmap.yaml
        ├── deployment.yaml
        ├── hpa.yaml
        ├── ingress.yaml
        ├── secret.yaml
        └── service.yaml
```

## Features
- **Configurable Replicas:** Scale the application up or down.
- **Configurable Resources:** Control CPU and memory limits/requests to ensure performance.
- **ConfigMaps & Secrets:** Inject application settings and sensitive credentials as environment variables.
- **Ingress:** Expose the application via an ingress controller with host-based routing.
- **Horizontal Pod Autoscaler (HPA):** Dynamically adjust the number of replicas based on CPU/Memory usage.
- **Multiple Environments:** Specific values files (`values-dev.yaml`, `values-qa.yaml`, `values-prod.yaml`) for seamless deployments across Dev, QA, and Prod environments.

## Environment Configurations
- **Dev:** 1 replica, smaller resources, Ingress enabled at `dev.myapp.local`, HPA disabled.
- **QA:** 2 replicas, medium resources, Ingress enabled at `qa.myapp.local`, HPA disabled.
- **Prod:** 3 replicas initially, higher resources, Ingress enabled at `myapp.local`, HPA enabled with a target of 80% CPU/Memory utilization and scaling between 3 to 10 replicas.

## Deployment Commands
First, navigate to the folder containing the chart:
```bash
cd my-app
```

**Development Environment:**
```bash
helm install my-release . -f values-dev.yaml -n dev --create-namespace
```

**QA Environment:**
```bash
helm install my-release . -f values-qa.yaml -n qa --create-namespace
```

**Production Environment:**
```bash
helm install my-release . -f values-prod.yaml -n prod --create-namespace
```

## Upgrade Commands
To upgrade an existing release:
```bash
helm upgrade my-release . -f values-dev.yaml -n dev
```

## Verification Commands
To test the syntax and templates without deploying:
```bash
helm lint .
helm template my-release . -f values-dev.yaml
```

To see the deployed application resources:
```bash
helm get all my-release -n dev
kubectl get all -n dev
kubectl get ingress -n dev
kubectl get hpa -n dev
```

## Cleanup Commands
To remove the release and free up resources:
```bash
helm uninstall my-release -n dev
helm uninstall my-release -n qa
helm uninstall my-release -n prod
```
