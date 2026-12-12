---
date: '2026-12-12T09:00:00-05:00'
draft: false
tags: ['kubernetes', 'cka', 'kvm', 'libvirt', 'linux', 'ubuntu']
title: '01. Cluster K8s para la CKA'
slug: 'cka-01-cluster-kubernetes-kvm'
---
{{< figure
  src="./cka-topologia.svg"
  alt="Arquitectura del cluster: control plane con API server, etcd, scheduler y controller-manager, y dos nodos worker con kubelet, kube-proxy y pods"
  link="/blog/2026/cka-01-cluster-kubernetes-kvm/cka-topologia.svg"
  target="_blank"
  width="700"
  height="auto"
  class="insert-image"
>}}

Te muestro cómo armo un cluster de Kubernetes para preparar la certificación **CKA** (Certified Kubernetes Administrator).

Para la CKA necesito un cluster que pueda instalar, romper y reparar las veces que haga falta. Por eso monto uno propio con **kubeadm**, en tres máquinas virtuales: un control plane (`cp1`) y dos workers (`w1` y `w2`).

<!--more-->

## cómo está organizado un cluster

Un cluster tiene dos tipos de máquinas:

- **Control plane:** decide y guarda el estado. Tiene cuatro componentes.
- **Workers:** ejecutan los pods, que son los que contienen tus contenedores.

| Componente | Dónde corre | Para qué sirve |
|---|---|---|
| **API server** | control plane | Puerta de entrada: todo pasa por aquí |
| **etcd** | control plane | Base de datos donde se guarda el estado |
| **scheduler** | control plane | Decide en qué worker va cada pod |
| **controller-manager** | control plane | Vigila que lo real coincida con lo que pediste |
| **kubelet** | cada nodo | Agente que ejecuta los pods asignados al nodo |
| **kube-proxy** | cada nodo | Reglas de red para los Services |

`kubectl` no forma parte del cluster: es el cliente con el que le hablo al API server. En este entorno lo uso desde `cp1`.

### ¿Qué pasa si cae el control plane?

Es parecido a perder la consola de administración de un clúster de virtualización: las VMs siguen corriendo en los hosts, pero no puedes crear, cambiar ni borrar nada.

- Los pods que ya corren en los workers **siguen funcionando**.
- `kubectl` deja de responder.
- Nadie reprograma un pod si se cae.

Por eso en producción el control plane son 3 o más máquinas. En este entorno es una sola.

En EKS, AKS y GKE la arquitectura es la misma; lo que cambia es que el proveedor gestiona el control plane. Por eso allí `kubectl get nodes` muestra solo los workers, y `kubectl` se usa desde mi PC o un bastion, con el kubeconfig que genera el proveedor. Para la CKA importa la versión kubeadm, porque el examen pide instalar, actualizar y reparar el cluster.

## la plataforma: KVM, QEMU y libvirt

Las VMs corren en mi equipo con Fedora. Son tres piezas que trabajan juntas:

| Pieza | Qué hace |
|---|---|
| **KVM** | Módulo del kernel que usa la virtualización por hardware de la CPU |
| **QEMU** | Emula el resto de la máquina: disco, red, video |
| **libvirt** | API y herramientas (`virsh`, virt-manager) para gestionar las VMs |

> En Fedora, KVM, QEMU y libvirt se instalan con el grupo de virtualización: `sudo dnf group install virtualization`.

## crear las VMs con cloud-init

Las tres VMs llevan Ubuntu Server 24.04, el sistema que usa el examen:

| Hostname | Rol | CPU | RAM | Disco |
|---|---|---|---|---|
| cp1 | control plane | 2 | 3 GB | 20 GB |
| w1 | worker | 2 | 2 GB | 20 GB |
| w2 | worker | 2 | 2 GB | 20 GB |

Uso la imagen *cloud* de Ubuntu y **cloud-init** para dejar en cada VM el hostname, un usuario con mi llave SSH y la IP fija, sin pasar por el instalador.

```bash
sudo mkdir -p /var/lib/libvirt/images/k8s && cd /var/lib/libvirt/images/k8s
sudo wget https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img -O base.img
```

Por cada VM cambio `NAME`, `IP` y `RAM`. Empiezo con `cp1`:

```bash
NAME=cp1; IP=192.168.124.10; RAM=3072
sudo qemu-img create -f qcow2 -F qcow2 -b base.img $NAME.qcow2 20G

cat > user-data <<EOF
#cloud-config
hostname: $NAME
users:
  - name: darwin
    sudo: ALL=(ALL) NOPASSWD:ALL
    shell: /bin/bash
    ssh_authorized_keys:
      - $(cat ~/.ssh/id_ed25519.pub)
EOF

cat > network-config <<EOF
version: 2
ethernets:
  enp1s0:
    addresses: [$IP/24]
    routes: [{to: default, via: 192.168.124.1}]
    nameservers: {addresses: [192.168.124.1, 1.1.1.1]}
EOF

echo "instance-id: $NAME" > meta-data
sudo xorriso -as mkisofs -o $NAME-seed.iso -V cidata -J -r user-data network-config meta-data

sudo virt-install --name $NAME --memory $RAM --vcpus 2 \
  --disk $NAME.qcow2 --disk $NAME-seed.iso,device=cdrom \
  --os-variant ubuntu24.04 --network network=default \
  --import --noautoconsole
```

Repito con `NAME=w1 IP=192.168.124.11 RAM=2048` y `NAME=w2 IP=192.168.124.12 RAM=2048`.

Si la interfaz no se llama `enp1s0`, la compruebo con `ip a` y ajusto `network-config`.

Compruebo que las tres están corriendo:

```bash
virsh list
```

```text
 Id   Name   State
----------------------
 1    cp1    running
 2    w1     running
 3    w2     running
```

Y entro por SSH a la primera:

```bash
ssh darwin@192.168.124.10
```

## preparar los nodos

Estos pasos se hacen **en las tres VMs**. Cambia el hostname en cada una.

```bash
# hostname (cp1, w1 o w2)
sudo hostnamectl set-hostname cp1

# nombres de las tres máquinas
cat <<EOF | sudo tee -a /etc/hosts
192.168.124.10 cp1
192.168.124.11 w1
192.168.124.12 w2
EOF

# desactivar swap
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab

# módulos de kernel
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
sudo modprobe overlay
sudo modprobe br_netfilter

# parámetros de red
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sudo sysctl --system
```

¿Por qué cada paso?

- **Swap desactivado:** el kubelet no arranca con swap activo por defecto.
- **`overlay`:** sistema de archivos en capas que usan los contenedores.
- **`br_netfilter` y `ip_forward`:** permiten que el tráfico de los pods pase por las reglas de red del nodo.

Compruebo el resultado:

```bash
swapon --show
lsmod | grep -E "^(overlay|br_netfilter)"
sysctl net.bridge.bridge-nf-call-iptables net.ipv4.ip_forward
```

```text
br_netfilter           32768  0
overlay               212992  18
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
```

`swapon --show` no muestra nada: no hay swap.

## containerd

Kubernetes necesita un runtime de contenedores. Uso **containerd**, también en las tres VMs:

```bash
sudo apt-get update
sudo apt-get install -y containerd

sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd
sudo systemctl enable containerd
```

El `sed` activa el *cgroup driver* de systemd, que debe coincidir con el del kubelet. Si no se cambia, el cluster se vuelve inestable.

```bash
containerd --version
systemctl is-active containerd
grep SystemdCgroup /etc/containerd/config.toml
```

```text
containerd github.com/containerd/containerd/v2 2.2.1
active
            SystemdCgroup = true
```

## snapshots

Cuando las tres VMs están listas, antes de instalar Kubernetes, tomo un snapshot de cada una. Si después rompo algo para practicar, vuelvo a este punto en minutos.

Con `cp1` apagada, tomo el snapshot:

```bash
virsh shutdown cp1
virsh snapshot-create-as cp1 base-limpio --description "SO y containerd listos"
virsh start cp1
```

Lo repito con `w1` y `w2`.

Para ver los snapshots de una VM y volver a uno:

```bash
virsh snapshot-list cp1
virsh snapshot-revert cp1 base-limpio
```

## conclusión

Con esto quedan tres VMs con Ubuntu, red fija, swap desactivado, los módulos y parámetros de red de Kubernetes, y containerd funcionando.

Lo siguiente: instalar kubeadm, levantar el control plane, unir los workers y elegir la red de los pods.

> Entorno de este post: Fedora 44, KVM con QEMU 10.2 y libvirt 12.0 (`virsh` y virt-manager), Ubuntu 24.04 en las VMs y containerd 2.2.1.
