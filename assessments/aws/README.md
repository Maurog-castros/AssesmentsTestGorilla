# aws

Preguntas originales de práctica. Intenta responder antes de abrir la solución.

## Q-001 — ¿Qué servicio permite administrar una clave propia para cifrar una instancia RDS?

1. IAM
2. KMS
3. Route 53
4. CloudWatch

<details><summary>Respuesta y explicación</summary>

**2. KMS**

KMS administra claves que RDS utiliza para cifrado en reposo.

</details>

## Q-002 — ¿Qué configuración permite replicar objetos nuevos a un bucket de otra región?

1. Versionado y replicación CRR
2. CloudFront
3. Política de expiración
4. Transfer Acceleration

<details><summary>Respuesta y explicación</summary>

**1. Versionado y replicación CRR**

CRR requiere versionado en ambos buckets y permisos de replicación.

</details>

## Q-003 — ¿Cómo conceder acceso temporal a una aplicación ECS?

1. Clave raíz
2. Rol IAM de tarea
3. Usuario compartido
4. Clave incrustada

<details><summary>Respuesta y explicación</summary>

**2. Rol IAM de tarea**

El rol de tarea proporciona credenciales temporales a la aplicación.

</details>

## Q-004 — ¿Qué componente distribuye solicitudes HTTP según rutas?

1. NAT Gateway
2. EBS
3. Application Load Balancer
4. IAM

<details><summary>Respuesta y explicación</summary>

**3. Application Load Balancer**

ALB opera en capa 7 y admite reglas por ruta.

</details>

## Q-005 — ¿Qué servicio filtra solicitudes web según reglas HTTP?

1. AWS Config
2. AWS WAF
3. AWS Backup
4. Amazon EBS

<details><summary>Respuesta y explicación</summary>

**2. AWS WAF**

WAF aplica reglas de inspección a solicitudes web.

</details>
