---
date: '2026-11-28T09:00:00-05:00'
draft: false
tags: ['aws', 'cloud', 'systems-manager', 'patch-manager', 'linux', 'soa-c03']
title: 'Patch Manager esencial: baselines, policy y compliance'
slug: 'patch-manager-esencial'
---
*SOA-C03*

{{< figure
  src="./patch-manager-arquitectura.svg"
  alt="Arquitectura de Patch Manager con Amazon Linux 2023 y RHEL 9"
  link="/blog/2026/patch-manager-esencial/patch-manager-arquitectura.svg"
  target="_blank"
  width="700"
  height="auto"
  class="insert-image"
>}}

**Patch Manager** es la herramienta de AWS Systems Manager para parchar servidores Linux, Windows y macOS de forma centralizada. Se apoya en tres elementos:

1. **Patch baseline:** permite definir qué parches se instalan, cuáles se excluyen y cuántos días esperar antes de aprobarlos.
2. **Patch policy:** permite elegir en qué servidores se aplica la baseline, con qué horario y si se reinician.
3. **Compliance:** permite ver qué servidores cumplen y qué parches le faltan a cada uno.

> En este lab parcho un Amazon Linux 2023 y un Red Hat Enterprise Linux 9, y comparo el antes y el después.

<!--more-->

## cómo funciona

El **SSM Agent** es el agente de Systems Manager que corre en cada servidor. Mantiene una conexión saliente por HTTPS (puerto 443) con Systems Manager y queda a la espera de órdenes, así que no hace falta abrir puertos de entrada. En el lab sale por la IP pública; en una red privada, por un NAT o VPC endpoints.

Cuando la policy lanza un parchado, el flujo es:

1. Patch Manager deja la orden en Systems Manager con el documento `AWS-RunPatchBaseline`. Un documento de SSM es parecido a un playbook de Ansible: una lista de pasos que se ejecutan en el servidor.
2. El agente recoge la orden por su conexión y ejecuta el documento.
3. El documento obtiene la baseline y, con `dnf`, consulta los repositorios del sistema desde el propio servidor: los de Amazon Linux o, en RHEL, los de Red Hat (RHUI).
4. `dnf` instala los parches aprobados y el agente reporta el resultado a Compliance.

## el laboratorio

Levanto 2 instancias con Terraform, con el rol de SSM, sin reglas de entrada y con el tag `Patch Group = sbx-linux`. Uso AMIs antiguas a propósito, para que haya parches pendientes.

Amazon Linux ya trae el SSM Agent. La de RHEL no, así que lo instalo en el script de `user_data` para que la instancia se registre en Systems Manager.

{{< figure
  src="./userdata-terraform.png"
  alt="Script de user_data que instala el SSM Agent en RHEL"
  link="./userdata-terraform.png"
  target="_blank"
  class="insert-image wide"
>}}

En **Fleet Manager** compruebo que las 2 aparecen en *Online*:

{{< figure
  src="./fleet.png"
  alt="Fleet Manager con las 2 instancias Online"
  link="./fleet.png"
  target="_blank"
  class="insert-image wide"
>}}

## las patch baselines

Una baseline reúne las reglas que deciden qué parches se aprueban. Las predefinidas de AWS no se pueden modificar y la mayoría espera 7 días antes de aprobar, por eso creo dos propias con 0 días (en producción, 7 o más).

Para que un paquete no se actualice, se agrega en **Rejected patches** con la acción Block.

| Baseline | Qué aprueba |
|---|---|
| `cqm-al2023-baseline` | `Security` y `Bugfix`, severidad `Critical` e `Important`, 0 días |
| `cqm-rhel-baseline` | RHEL 9: `Security` y `Bugfix`, severidad `Critical` e `Important`, 0 días |

Así queda la baseline de RHEL:

{{< figure
  src="./rhel-reglas.png"
  alt="Reglas de aprobación de cqm-rhel-baseline"
  link="./rhel-reglas.png"
  target="_blank"
  class="insert-image wide"
>}}

Y mis dos baselines:

{{< figure
  src="./baselines.png"
  alt="Baselines propias de Amazon Linux 2023 y RHEL"
  link="./baselines.png"
  target="_blank"
  class="insert-image wide"
>}}

Dejo sin marcar *Default patch baseline*: si se marca, pasa a aplicarse a los servidores de ese sistema operativo que no tengan otra baseline asignada.

## cómo estaban los servidores

Antes de parchar, tomo evidencia de la versión de 5 paquetes desde **Session Manager** o por terminal:

```bash
aws ssm start-session --target <instance-id>

hostnamectl
rpm -q openssl openssh-server sudo systemd amazon-ssm-agent
```

Captura de RHEL 9.7 antes de parchar:

{{< figure
  src="./rhel-version-antes.png"
  alt="RHEL 9.7 antes de parchar"
  link="./rhel-version-antes.png"
  target="_blank"
  class="insert-image wide"
>}}

## la patch policy (quick setup)

Creo una sola policy para los dos Linux, con baselines, targets, horarios y rate control. Cada servidor usa la baseline de su sistema operativo:

| Campo | Valor |
|---|---|
| Patch operation | Scan and install |
| Scan | Diario, 01:00 UTC; el primero corre al crear la policy |
| Install | Domingos, 02:00 UTC, con *Wait to install updates until first CRON interval* |
| Reboot if needed | ✅ |
| Baselines | `cqm-al2023-baseline` y `cqm-rhel-baseline` |
| Targets | Tag `Patch Group` = `sbx-linux` |
| Rate control | Concurrency 1, error threshold 1, en número, no en porcentaje |
| Instance profile options | ✅ |
| Local deployment roles | Create and use new IAM local deployment roles |

{{< figure
  src="./08a.png"
  alt="Formulario de la patch policy"
  link="./08a.png"
  target="_blank"
  class="insert-image wide"
>}}

En Targets dejo la región actual y selecciono los servidores por tag:

{{< figure
  src="./policy-targets.png"
  alt="Targets de la patch policy: tag Patch Group sbx-linux"
  link="./policy-targets.png"
  target="_blank"
  class="insert-image wide"
>}}

Rate control: parcho un servidor a la vez y, si los fallos superan el umbral, se detiene el despliegue. Así un parche defectuoso no afecta a toda la flota.

Ojo con las dos opciones de IAM: *Instance profile options* da permisos a las EC2; *Local deployment roles* son los roles con los que CloudFormation despliega la policy. Si ahí pones el rol de las EC2, falla.

## el antes

Al crear la policy corre el Scan: compara lo instalado con la baseline y reporta, sin instalar. Esta captura de **Compliance reporting** la tomé con el Amazon Linux 2023 ya parchado (*Compliant*) y el RHEL todavía Non-compliant.

{{< figure
  src="./11.png"
  alt="Compliance del patch group sbx-linux: 1 Compliant y 1 Non-compliant"
  link="./11.png"
  target="_blank"
  class="insert-image wide"
>}}

El detalle del RHEL antes de instalar muestra 245 actualizaciones pendientes:

{{< figure
  src="./rhel-antes.png"
  alt="Detalle de parches del RHEL antes de instalar: 245 pendientes"
  link="./rhel-antes.png"
  target="_blank"
  class="insert-image wide"
>}}

## instalar

Con *Wait to install* marcado, nada se instala hasta el horario programado. Para no esperar, en **State Manager** selecciono la asociación de instalación y uso Apply association now.

Un parche en *Installed pending reboot* está instalado, pero puede no estar activo hasta reiniciar; con Reboot if needed el servidor se reinicia.

> En producción: configuro Custom scan schedule y Custom install schedule con la hora de la ventana de mantenimiento.

## el después: qué se actualizó

En Compliance reporting los 2 servidores quedan en Compliant:

{{< figure
  src="./compliance-despues.png"
  alt="Compliance: los 2 servidores en Compliant"
  link="./compliance-despues.png"
  target="_blank"
  class="insert-image wide"
>}}

Amazon Linux 2023 queda con 101 parches instalados y ninguno pendiente:

{{< figure
  src="./al2023-parches.png"
  alt="Parches instalados en Amazon Linux 2023"
  link="./al2023-parches.png"
  target="_blank"
  class="insert-image wide"
>}}

### paquetes de Amazon Linux 2023: antes y después

| Amazon Linux 2023 | Antes | Después |
|---|---|---|
| Versión | 2023.11.20260526 | 2023.12.20261127 |
| Kernel | 6.1.172-216.329 | 6.1.190-237.446 |
| `openssl` | 3.5.5-1 (0.4) | 3.5.8-1 (0.3) |
| `openssh-server` | 8.7p1-8 (0.18) | sin cambios |
| `sudo` | 1.9.15-1.p5 (0.3) | 1.9.15-1.p5 (0.4) |
| `systemd` | 252.23-11 | 252.23-15 |
| `amazon-ssm-agent` | 3.3.4108.0 | 3.3.5828.0 |

RHEL queda con 474 parches instalados y ninguno pendiente:

{{< figure
  src="./rhel-parches.png"
  alt="Parches instalados en RHEL: 474 y ninguno pendiente"
  link="./rhel-parches.png"
  target="_blank"
  class="insert-image wide"
>}}

Además, el sistema pasó de RHEL 9.7 a 9.9: con *Product* en *All* y sin fijar la versión en el servidor, el parchado también sube de versión menor.

{{< figure
  src="./rhel-version-despues.png"
  alt="RHEL 9.9 después de parchar"
  link="./rhel-version-despues.png"
  target="_blank"
  class="insert-image wide"
>}}

### paquetes de RHEL: antes y después

| RHEL | Antes | Después |
|---|---|---|
| Versión | 9.7 | 9.9 |
| Kernel | 5.14.0-611.55.1.el9_7 | 5.14.0-741.28.1.el9_9 |
| `openssl` | 3.5.1-7 | 3.5.9-1 |
| `openssh-server` | 8.7p1-49 | 9.9p1-15 |
| `sudo` | 1.9.5p2-15 | 1.9.17p2-4 |
| `systemd` | 252-55 | 252-79 |
| `amazon-ssm-agent` | 3.3.5828.0 | sin cambios |

## conclusión

Con Patch Manager, la baseline define qué parches se aprueban, la policy a qué servidores y cuándo se aplican, y Compliance muestra quién cumple. Al terminar el lab borro la policy, porque sus ejecuciones se cobran.

Siguiente entrega: avisos con EventBridge + SNS.
