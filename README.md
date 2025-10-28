# 📊 Real-Time Monitoring on Amazon EKS using Prometheus & Grafana

### 🚀 Overview
This project demonstrates a **complete hands-on setup** of **Prometheus** and **Grafana dashboards** on an **Amazon EKS (Elastic Kubernetes Service)** cluster using **Helm charts**.  

It provides a full observability stack for monitoring Kubernetes metrics, node health, workloads, and application performance in real time.

## Screenshots
- Grafana dashbord after microservices deployment on EKS cluster - screenshots/Grafana_Dashboard.png

---

## 🧠 Key Objectives
- Deploy an **Amazon EKS cluster** using `eksctl`
- Install and configure **Prometheus** and **Grafana** using **Helm**
- Enable **real-time visualization** of cluster and application metrics
- Monitor a sample **Java microservice** deployed on the EKS cluster
- Learn **Helm-based deployment**, **OIDC IAM role setup**, and **Kubernetes monitoring**

---

## 🧰 Tech Stack
- **AWS Services:** EC2, IAM, EKS  
- **Monitoring Tools:** Prometheus, Grafana  
- **Deployment:** Helm 3, kubectl, eksctl  
- **Languages:** YAML, Shell  
- **Application:** Java (Spring Boot demo app)

---

## 🧑‍💻 Step-by-Step Implementation

### **Step 1 – Setup EC2 Instance**
- Instance Type: `t2.medium`  
- AMI: `Ubuntu`  
- Region: `us-east-1`

#### **Step 1.1 – Create IAM Role**
Go to **IAM → Create Role → Select EC2 → Attach Full Admin Access**.

#### **Step 1.2 – Attach IAM Role to EC2**
Navigate to your EC2 instance → **Actions → Security → Modify IAM Role** → Attach the newly created role.

---

### **Step 2 – Install and Configure AWS CLI**
```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
sudo apt install unzip -y
unzip awscliv2.zip
sudo ./aws/install
```
### **Step 3 – Install and Setup kubectl**
``` bash
curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s \
https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin
kubectl version --short
```
### **Step 4 – Install and Setup eksctl**
``` bash
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin
eksctl version
```
### **Step 5 – Install Helm**
``` bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh
helm version
```
### **Step 6 – Install Helm**
``` bash
eksctl create cluster \
--name eks2 \
--version 1.24 \
--region us-east-1 \
--nodegroup-name worker-nodes \
--node-type t2.medium \
--nodes 2 \
--nodes-min 2 \
--nodes-max 3
```
If you encounter an error:
``` bash
aws eks update-kubeconfig --region us-east-1 --name eks2
```
### **Step 7 – Install Kubernetes Metrics Server**
``` bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl get deployment metrics-server -n kube-system
```
### **Step 8 – Install Prometheus via Helm**
``` bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
kubectl create namespace prometheus

helm install prometheus prometheus-community/prometheus \
--namespace prometheus \
--set alertmanager.persistentVolume.storageClass="gp2" \
--set server.persistentVolume.storageClass="gp2"
```

### **Step 9 – Configure IAM OIDC Provider**
``` bash
oidc_id=$(aws eks describe-cluster --name eks2 --region us-east-1 --query "cluster.identity.oidc.issuer" --output text | cut -d '/' -f 5)
aws iam list-open-id-connect-providers | grep $oidc_id | cut -d "/" -f4

eksctl utils associate-iam-oidc-provider --cluster eks2 --approve --region us-east-1
```
### **Step 10 – Create IAM Service Account for EBS CSI Driver**
``` bash
eksctl create iamserviceaccount \
--name ebs-csi-controller-sa \
--namespace kube-system \
--cluster eks2 \
--attach-policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy \
--approve \
--role-only \
--role-name AmazonEKS_EBS_CSI_DriverRole \
--region us-east-1
```
Attach the role:
``` bash
eksctl create addon --name aws-ebs-csi-driver --cluster eks2 \
--service-account-role-arn arn:aws:iam::<your-account-id>:role/AmazonEKS_EBS_CSI_DriverRole \
--force --region us-east-1
```
### **Step 11 – Verify Prometheus**
``` bash
kubectl get pods -n prometheus
kubectl port-forward deployment/prometheus-server 9090:9090 -n prometheus
```
Access in your EC2 instance:
``` bash
curl localhost:9090/graph
```
### **Step 12 – Install Grafana via Helm**
``` bash
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
kubectl create namespace grafana

helm install grafana grafana/grafana \
--namespace grafana \
--set persistence.storageClassName="gp2" \
--set persistence.enabled=true \
--set adminPassword='EKS!sAWSome' \
--set service.type=LoadBalancer
```
Check services:
``` bash
kubectl get pods -n grafana
kubectl get svc -n grafana
```
Access Grafana via the Load balancer DNS URL:
``` bash
<load balancer dns url>
Username: admin
Password: EKS!sAWSome
```
### **Step 13 – Add Prometheus as Grafana Data Source**
1. Navigate to Grafana → Configuration → Data Sources
2. Click Add Data Source → Prometheus\
3. Set URL:
``` bash
http://prometheus-server.prometheus.svc.cluster.local
```
4. Click Save & Test

### **Step 14 – Import Grafana Dashboard**
Import a prebuilt Kubernetes dashboard from Grafana Labs:
. Dashboard ID: 6417
. Data source: Prometheus

### **Step 15 – Deploy Sample Java Microservices Application**
``` bash
https://github.com/satheesh-kamadani/microservices-kubernetes-deployment.git
cd kubernetes
kubectl apply -f shopfront-service.yaml
kubectl apply -f productcatalog-service.yaml
kubectl apply -f stockmanager-service.yaml

kubectl get deployment
kubectl get pods
```
Now, visualize Java app metrics in Grafana in real time.

### **Step 16 – Clean Up**
``` bash
eksctl delete cluster --name eks2 --region us-east-1
```

