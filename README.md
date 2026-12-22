# Kubernetes: gobierno de plataforma por equipo

Plantilla para dar a cada equipo su propio espacio en un clúster compartido, con aislamiento, límites y reglas verificadas de forma automática.

## Qué incluye

| Carpeta | Contenido |
|---|---|
| `base/` | Namespace con Pod Security Standards, cuota de recursos, límites por defecto, NetworkPolicies y RBAC. Se aplica con Kustomize. |
| `policies/gatekeeper/` | Políticas de admisión con OPA Gatekeeper: etiquetas obligatorias y bloqueo de imágenes sin versión o con `latest`. |

## Modelo de aislamiento

```mermaid
flowchart TB
    subgraph Clúster
      subgraph NS_A[namespace equipo-a]
        Q[ResourceQuota y LimitRange]
        N[NetworkPolicy: denegar todo + excepciones]
        R[RBAC por grupo de Entra ID]
      end
      G[Gatekeeper: políticas de admisión]
    end
    G -. valida .-> NS_A
```

- **Red:** todo denegado por defecto. Solo se permite DNS, tráfico dentro del namespace y entrada desde el ingress.
- **Recursos:** cuota por equipo y valores por defecto para que ningún pod quede sin límites.
- **Seguridad de pods:** `baseline` aplicado y `restricted` en modo aviso y auditoría.
- **Acceso:** rol de desarrollador acotado al namespace, asignado a un grupo.
- **Políticas:** Gatekeeper rechaza imágenes sin versión y avisa si faltan etiquetas. Empieza en `warn` y pasa a `deny` cuando el equipo cumple.

## Uso

```bash
kubectl apply -k base/
kubectl apply -f policies/gatekeeper/
```

Para un equipo nuevo, copia `base/`, cambia el nombre del namespace y el grupo del `RoleBinding`.

## Validación

- Los manifiestos se validan con `kubeconform` en cada pull request.
- Las políticas Rego se comprobaron con `opa check` y casos de prueba (imagen con `latest`, imagen sin etiqueta y etiquetas faltantes).

## Límites

Requiere un clúster con una CNI que aplique NetworkPolicies (por ejemplo, Calico) y Gatekeeper instalado. Cuotas y nombres son valores de ejemplo.
