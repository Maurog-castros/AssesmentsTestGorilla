# kubernetes

Preguntas originales de práctica. Intenta responder antes de abrir la solución.

## Q-025 — ¿Qué probe determina si un Pod debe recibir tráfico de un Service?

1. Liveness
2. Startup
3. Readiness
4. DNS

<details><summary>Respuesta y explicación</summary>

**3. Readiness**

Readiness indica si el contenedor está listo para recibir tráfico.

</details>

## Q-026 — ¿Qué recurso mantiene réplicas de una aplicación sin estado y gestiona actualizaciones?

1. Secret
2. Deployment
3. ConfigMap
4. ServiceAccount

<details><summary>Respuesta y explicación</summary>

**2. Deployment**

Deployment gestiona ReplicaSets y actualizaciones declarativas.

</details>
