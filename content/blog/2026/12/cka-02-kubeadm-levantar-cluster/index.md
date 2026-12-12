---
date: '2026-12-12T09:30:00-05:00'
draft: false
tags: ['kubernetes', 'cka', 'kubeadm', 'calico', 'containerd', 'ubuntu']
title: '02. Instalar kubeadm y levantar el cluster'
slug: 'cka-02-kubeadm-levantar-cluster'
---
Con las tres VMs listas, instalo **kubeadm** y levanto el cluster: primero el control plane, luego la red de los pods y al final los workers. Termino con un nginx de prueba para comprobar que todo responde.

<!--more-->

## instalar kubeadm, kubelet y kubectl

En las **tres VMs**. Tres paquetes, cada uno con su función:

- **kubeadm:** crea el cluster y une los nodos.
- **kubelet:** el agente que corre en cada nodo y ejecuta los pods.
- **kubectl:** el cliente para hablarle al API server.

```bash
K8S_MINOR=v1.37

sudo apt-get install -y apt-transport-https ca-certificates curl gpg
sudo mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/${K8S_MINOR}/deb/Release.key \
  | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/${K8S_MINOR}/deb/ /" \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
sudo systemctl enable --now kubelet
```

El `apt-mark hold` evita que un `apt upgrade` cualquiera cambie la versión del cluster por sorpresa. Las actualizaciones de Kubernetes se hacen a propósito, y esa es una de las prácticas de la CKA.

```bash
kubeadm version -o short
kubelet --version
```

```text
v1.37.3
Kubernetes v1.37.3
```

## inicializar el control plane

Solo en `cp1`:

```bash
sudo kubeadm init \
  --apiserver-advertise-address=192.168.124.10 \
  --pod-network-cidr=10.244.0.0/16

mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

- `--apiserver-advertise-address`: la IP por la que el API server atiende.
- `--pod-network-cidr`: el rango de IPs que van a recibir los pods. Más adelante tiene que coincidir con el de la red de pods.
- Lo que sigue copia el kubeconfig para poder usar `kubectl` sin `sudo`.

Al terminar, `kubeadm init` imprime el comando `kubeadm join` para unir los workers. Si se pierde, se genera de nuevo:

```bash
kubeadm token create --print-join-command
```

kubeadm despliega los componentes del control plane como *static pods*: los define con archivos en `/etc/kubernetes/manifests`, y el kubelet de `cp1` los mantiene vivos.

```bash
ls /etc/kubernetes/manifests
```

```text
etcd.yaml
kube-apiserver.yaml
kube-controller-manager.yaml
kube-scheduler.yaml
```

Son los cuatro componentes del control plane.

## la red de los pods: Calico

Sin una red de pods, los nodos no pasan a `Ready` y los pods no se pueden comunicar entre nodos. Esa red la da un plugin CNI. Uso **Calico**, porque también aplica NetworkPolicies, un tema de la CKA que Flannel no cubre.

Descargo el manifiesto y ajusto el rango de IPs para que coincida con el `--pod-network-cidr`:

```bash
curl -O https://raw.githubusercontent.com/projectcalico/calico/v3.33.1/manifests/calico.yaml

sed -i -e 's|# - name: CALICO_IPV4POOL_CIDR|- name: CALICO_IPV4POOL_CIDR|' \
       -e 's|#   value: "192.168.0.0/16"|  value: "10.244.0.0/16"|' calico.yaml

kubectl apply -f calico.yaml
```

Calico trae por defecto `192.168.0.0/16`, un rango que **se cruza con la red de las VMs** (`192.168.124.0/24`) y causaría conflictos de rutas. Por eso el `sed` lo activa con `10.244.0.0/16`.

## unir los workers

En `w1` y `w2`, con el comando que imprimió `kubeadm init`:

```bash
sudo kubeadm join 192.168.124.10:6443 --token <TOKEN> \
  --discovery-token-ca-cert-hash sha256:<HASH>
```

## verificar

Desde `cp1`:

```bash
kubectl get nodes
```

```text
NAME   STATUS   ROLES           AGE    VERSION
cp1    Ready    control-plane   6d3h   v1.37.3
w1     Ready    <none>          6d3h   v1.37.3
w2     Ready    <none>          6d3h   v1.37.3
```

Los tres en `Ready`. Y los pods del sistema:

```bash
kubectl get pods -n kube-system
```

```text
NAME                                       READY   STATUS    RESTARTS     AGE
calico-kube-controllers-79d7bcf7fd-hrhkz   1/1     Running   2 (8h ago)   6d3h
calico-node-4t85j                          1/1     Running   2 (8h ago)   6d3h
calico-node-52mzh                          1/1     Running   2 (8h ago)   6d3h
calico-node-p6ttn                          1/1     Running   2 (8h ago)   6d3h
coredns-559f6c778d-d799f                   1/1     Running   2 (8h ago)   6d3h
coredns-559f6c778d-hwnpp                   1/1     Running   2 (8h ago)   6d3h
etcd-cp1                                   1/1     Running   2 (8h ago)   6d3h
kube-apiserver-cp1                         1/1     Running   2 (8h ago)   6d3h
kube-controller-manager-cp1                1/1     Running   2 (8h ago)   6d3h
kube-proxy-hkshw                           1/1     Running   2 (8h ago)   6d3h
kube-proxy-qll74                           1/1     Running   2 (8h ago)   6d3h
kube-proxy-xglkf                           1/1     Running   2 (8h ago)   6d3h
kube-scheduler-cp1                         1/1     Running   2 (8h ago)   6d3h
```

- Un `calico-node` y un `kube-proxy` por cada nodo.
- Los cuatro componentes del control plane, todos con `-cp1` en el nombre.
- Dos réplicas de `coredns`, el DNS interno del cluster.

## probar con un nginx

Levanto un pod de prueba:

```bash
kubectl run nginx-prueba --image=nginx
kubectl get pod nginx-prueba -o wide
```

```text
NAME           READY   STATUS    RESTARTS   AGE   IP              NODE   NOMINATED NODE   READINESS GATES
nginx-prueba   1/1     Running   0          2s    10.244.190.69   w1     <none>           <none>
```

El scheduler lo mandó a `w1`, y recibió una IP de la red de pods (`10.244.190.69`), no la de la VM. Le hago una petición desde `cp1`, que es otro nodo:

```bash
curl -s http://10.244.190.69 | grep "<title>"
```

```text
<title>Welcome to nginx!</title>
```

Responde: la red de pods funciona entre nodos. Borro el pod:

```bash
kubectl delete pod nginx-prueba
```

## snapshot

Con el cluster sano, antes de empezar a practicar y romper cosas, tomo un snapshot de cada VM. Así vuelvo a este punto en minutos.

Con `cp1` apagada, tomo el snapshot:

```bash
virsh shutdown cp1
virsh snapshot-create-as cp1 cluster-base --description "Cluster instalado y sano"
virsh start cp1
```

Lo repito con `w1` y `w2`.

Para ver los snapshots de una VM y volver a uno:

```bash
virsh snapshot-list cp1
virsh snapshot-revert cp1 cluster-base
```

## conclusión

El cluster queda con un control plane y dos workers, red de pods con Calico y un pod de prueba que responde desde otro nodo, y con un snapshot para volver atrás cuando algo se rompa.

> Entorno de este post: Kubernetes v1.37.3, containerd 2.2.1 y Calico v3.33.1, sobre Ubuntu 24.04.
