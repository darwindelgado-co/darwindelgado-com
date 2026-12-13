---
date: '2026-12-12T10:00:00-05:00'
draft: false
tags: ['kubernetes', 'cka', 'kubectl', 'yaml']
title: '03. kubectl rápido: comandos y YAML'
slug: 'cka-03-kubectl-rapido'
---
En la CKA casi todo se hace con `kubectl`, y el tiempo es limitado. La idea es escribir lo mínimo: crear con comandos, generar el YAML en vez de escribirlo desde cero y consultar los campos sin salir de la terminal.

<!--more-->

## preparar el terminal

En `cp1` dejo tres atajos en el `~/.bashrc`:

```bash
alias k=kubectl
export do="--dry-run=client -o yaml"
export now="--force --grace-period 0"
```

- `k` en vez de `kubectl`.
- `$do` genera el YAML de un recurso sin crearlo.
- `$now` borra sin esperar el tiempo de gracia del pod.

Para practicar uso un namespace aparte, así lo borro todo al final:

```bash
k create namespace demo
```

Un namespace es como una carpeta del cluster. Kubernetes crea cuatro por su cuenta: `default`, `kube-system`, `kube-public` y `kube-node-lease`. Si no indico otro con `-n`, los recursos van a `default`.

## crear con comandos

Crear con comandos es más rápido que escribir YAML:

```bash
k -n demo run web --image=nginx
k -n demo create deployment app --image=nginx:1.26 --replicas=3
k -n demo expose deployment app --port=80
```

```bash
k -n demo get all
```

```text
NAME                       READY   STATUS    RESTARTS   AGE
pod/app-55f478fc5d-2zpbl   1/1     Running   0          8s
pod/app-55f478fc5d-dc9tz   1/1     Running   0          8s
pod/app-55f478fc5d-nnfw2   1/1     Running   0          8s
pod/web                    1/1     Running   0          8s

NAME          TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
service/app   ClusterIP   10.99.180.91   <none>        80/TCP    8s

NAME                  READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/app   3/3     3            3           8s

NAME                             DESIRED   CURRENT   READY   AGE
replicaset.apps/app-55f478fc5d   3         3         3       8s
```

Un solo comando de `create deployment` crea tres cosas: el deployment, su ReplicaSet y los tres pods.

## generar el YAML

Cuando hace falta algo que el comando no permite, genero el esqueleto con `$do`, lo edito y lo aplico:

```bash
k run web2 --image=nginx $do
```

```text
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: web2
  name: web2
spec:
  containers:
  - image: nginx
    name: web2
    resources: {}
  dnsPolicy: ClusterFirst
  restartPolicy: Always
status: {}
```

El flujo completo:

```bash
k run web2 --image=nginx $do > pod.yaml
vim pod.yaml
k apply -f pod.yaml
```

## encontrar campos con explain

No hace falta recordar el YAML: se consulta con `explain`.

```bash
k explain pod.spec.containers.resources
```

```text
KIND:       Pod
VERSION:    v1

FIELD: resources <ResourceRequirements>

DESCRIPTION:
    Compute Resources required by this container. Cannot be updated. More info:
    https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/
```

Se puede bajar nivel por nivel: `pod.spec`, `pod.spec.containers`, `pod.spec.containers.resources`.

## ver con más detalle

```bash
k -n demo get pods -o wide
```

```text
NAME                   READY   STATUS    RESTARTS   AGE   IP              NODE   NOMINATED NODE   READINESS GATES
app-55f478fc5d-2zpbl   1/1     Running   0          8s    10.244.80.198   w2     <none>           <none>
app-55f478fc5d-dc9tz   1/1     Running   0          8s    10.244.80.199   w2     <none>           <none>
app-55f478fc5d-nnfw2   1/1     Running   0          8s    10.244.190.71   w1     <none>           <none>
web                    1/1     Running   0          8s    10.244.190.70   w1     <none>           <none>
```

Con `-o wide` veo la IP de cada pod y el nodo donde corre.

## modificar lo que ya existe

Escalar, cambiar la imagen y deshacer:

```bash
k -n demo scale deployment app --replicas=5
k -n demo set image deployment/app nginx=nginx:1.27
k -n demo rollout status deployment/app
```

```text
deployment "app" successfully rolled out
```

El deployment guarda un historial de revisiones:

```bash
k -n demo rollout history deployment/app
```

```text
deployment.apps/app 
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
```

Si algo sale mal, se vuelve a la revisión anterior:

```bash
k -n demo rollout undo deployment/app
```

El deployment vuelve a `nginx:1.26`. En una actualización los pods nuevos se crean poco a poco mientras los viejos se retiran, por eso el cambio tarda unos segundos.

## depurar

```bash
k -n demo logs deployment/app
k -n demo exec web -- hostname -i
```

```text
10.244.190.70
```

- `logs deployment/app` elige uno de los pods del deployment, sin necesidad de saber su nombre completo.
- `exec` ejecuta un comando dentro del pod. La IP es la del pod, la misma que aparece en `get pods -o wide`.

## borrar

Como todo lo creé dentro del namespace `demo`, lo borro de una vez:

```bash
k delete namespace demo
```

Borra el namespace y todo lo que había dentro.

## conclusión

Los comandos que más repito son `run`, `create` y `expose` para crear, `$do` para generar el YAML, `explain` para consultar los campos y `rollout undo` para deshacer.

> Entorno de este post: Kubernetes v1.37.3, con `kubectl` en `cp1`.
