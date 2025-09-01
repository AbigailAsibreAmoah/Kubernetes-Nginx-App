# Kubernetes Nginx Deployment with Minikube

A complete Kubernetes project demonstrating nginx web server deployment, scaling, and service exposure using Minikube.

## Project Overview

This project demonstrates how to:
- Deploy an nginx web server on Kubernetes
- Scale deployments from 2 to 5 replicas
- Expose services and access them via browser
- Manage Kubernetes resources effectively

## Prerequisites

- Minikube installed and running
- kubectl configured
- Basic terminal/command line knowledge

## Project Structure

```
Room3/
├── nginx-app.yaml          # Main deployment configuration
├── nginx-app-service.yaml  # Service configuration
└── README.md              # This file
```

## Quick Start

### 1. Verify Your Setup
```bash
$ minikube version
minikube version: v1.36.0

$ minikube status
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured

$ kubectl version --client
Client Version: v1.33.4
Kustomize Version: v5.6.0
```

### 2. Deploy the Application
```bash
$ kubectl apply -f nginx-app.yaml
deployment.apps/nginx-deployment created
service/nginx-service unchanged
```

### 3. Verify Deployment
Check running services:
```bash
$ kubectl get svc
NAME            TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
kubernetes      ClusterIP   10.96.0.1        <none>        443/TCP        4h49m
nginx-service   NodePort    10.103.215.192   <none>        80:30080/TCP   121m
```

Check running pods:
```bash
$ kubectl get pods
NAME                              READY   STATUS    RESTARTS   AGE
nginx-deployment-96b9d695-4xfz4   1/1     Running   0          10m
nginx-deployment-96b9d695-kt94k   1/1     Running   0          10m
```

### 4. Access the Application
```bash
$ minikube service nginx-service
Starting tunnel for service nginx-service.
Opening service default/nginx-service in default browser...
```

**Result:** Browser opens nginx welcome page at `http://127.0.0.1:54076`

### 5. Scale the Deployment
```bash
$ kubectl scale deployment nginx-deployment --replicas=5
deployment.apps/nginx-deployment scaled

$ kubectl get pods
NAME                              READY   STATUS    RESTARTS   AGE
nginx-deployment-96b9d695-4xfz4   1/1     Running   0          20m
nginx-deployment-96b9d695-f694v   1/1     Running   0          60s
nginx-deployment-96b9d695-g875s   1/1     Running   0          60s
nginx-deployment-96b9d695-kt94k   1/1     Running   0          20m
nginx-deployment-96b9d695-ptg65   1/1     Running   0          60s
```

## Command Reference

| Command | Purpose |
|---------|---------|
| `kubectl get pods` | List all pods |
| `kubectl get svc` | List all services |
| `kubectl apply -f <file>` | Apply configuration |
| `kubectl scale deployment <name> --replicas=<number>` | Scale deployment |
| `minikube service <service-name>` | Access service in browser |
| `minikube status` | Check cluster status |

## Validation Checklist

**Minikube Status Verification:**
- host: Running
- kubelet: Running  
- apiserver: Running
- kubeconfig: Configured

**Pod Status Verification:**
- READY: 1/1
- STATUS: Running
- RESTARTS: Low number (0-2)

**Service Access Verification:**
- Service tunnel starts successfully
- Browser opens application automatically
- Nginx welcome page displays correctly

## Configuration Files

### nginx-app.yaml
Contains the main deployment and service configuration for the nginx application. Defines pod specifications, replica count, and service exposure settings.

### nginx-app-service.yaml
Service-specific configuration file for exposing the nginx deployment to external traffic through NodePort service type.

## Implementation Notes

- Maintain terminal session when using `minikube service` command on Windows
- Monitor deployment status regularly using `kubectl get pods`
- Verify current directory before applying configuration files
- Use `kubectl describe` commands for detailed resource information

## Technical Specifications

- **Kubernetes Version:** v1.33.4
- **Minikube Version:** v1.36.0
- **Service Type:** NodePort
- **Default Replica Count:** 2
- **Scaled Replica Count:** 5
- **Container Image:** nginx (latest)

---

**Project Status:** Production Ready  
**Last Updated:** Current Date
