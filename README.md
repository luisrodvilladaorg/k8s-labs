# K8s Labs
# k8s-labs
═══════════════════════════════════════════════════════════
RESUMEN DE SESIÓN — Labs Kubernetes NetworkPolicy
Fecha: 10/04/2026
═══════════════════════════════════════════════════════════

INFRAESTRUCTURA CONFIGURADA
─────────────────────────────
- VM Debian 12 clonada, k3s desinstalado
- kind v0.27.0 instalado
- Cluster creado: calico-lab (1 control-plane + 1 worker)
- CNI: Calico v3.29.3 (reemplaza kindnet para soportar NetworkPolicy)
- Repo creado: k8s-labs → github.com/luisrodvilladaorg/k8s-labs
- VS Code SSH configurado: Host kind-lab → usuario1@192.168.1.26

LABS COMPLETADOS
─────────────────────────────
LAB 01 — Egress DNS Only
  - Archivo: network-policies/01-egress-dns-only/network-policy.yaml
  - Concepto: permitir solo egress puerto 53 (UDP/TCP)
  - Aprendizaje: NetworkPolicy descarta paquetes en silencio (no "forbidden")
  - Prueba: nslookup ✅ / wget http ❌ timeout

LAB 02 — Deny All + Allow Específico
  - Archivos: 02-deny-all-allow-specific/01-deny-all-ingress.yaml
              02-deny-all-allow-specific/02-allow-frontend-to-backend.yaml
  - Concepto: deny all implícito + allow explícito por labels
  - Aprendizaje: podSelector en spec = a quién aplica
                 podSelector en ingress.from = quién puede entrar
  - Prueba: frontend→backend ✅ / test-pod→backend ❌ timeout

LAB 03 — Namespace Isolation
  - Archivo: network-policies/03-namespace-isolation/namespace-isolation.yaml
  - Concepto: podSelector: {} = selecciona TODOS los pods del namespace
  - Aprendizaje: pods del mismo namespace se comunican,
                 pods de otros namespaces bloqueados
  - Prueba: test-a(team-a)→app-a ✅ / app-b(team-b)→app-a ❌ exit code 28

LAB 04 — Egress CIDR
  - Archivo: network-policies/04-egress-cidr/egress-cidr.yaml
  - Concepto: ipBlock + cidr para restringir egress a IP externa específica
  - Aprendizaje: /32 = host único
                 siempre incluir bloque puerto 53 o se pierde DNS
                 curl -v muestra diferencia entre conexión establecida y timeout
                 2>&1 redirige stderr a stdout para capturar output de curl
  - Prueba: 216.58.204.174 ✅ (301 redirect visible) / 1.1.1.1 ❌ timeout

CONCEPTOS CLAVE CONSOLIDADOS
─────────────────────────────
- Flannel NO soporta NetworkPolicy → usar Calico o Canal
- kind necesita disableDefaultCNI: true para instalar Calico manualmente
- NetworkPolicy es deny implícito — solo defines lo que permites
- podSelector: {} = todos los pods (no "ninguno")
- Pods sin proceso principal (busybox, alpine, netshoot) necesitan sleep
- --restart=Never crea Pod directo, no Deployment
- curl -v + 2>&1 para debugging de conectividad detallado
- exit code 28 = timeout en curl

PENDIENTE PRÓXIMA SESIÓN
─────────────────────────────
- Lab 05: continuar serie NetworkPolicy
- Observabilidad (punto débil identificado en simulación)
- Commit + documentación repo k8s-labs al finalizar cada bloque
- kind-lab: IP 192.168.1.26 puede cambiar si router reasigna DHCP
  → pendiente fijar IP por MAC en router

═══════════════════════════════════════════════════════════

═══════════════════════════════════════════════════════════
RESUMEN DE SESIÓN — Labs Kubernetes NetworkPolicy (continuación)
Fecha: 10/04/2026
═══════════════════════════════════════════════════════════

LABS COMPLETADOS
─────────────────────────────
LAB 05 — Default Deny Ingress
  - Archivos: 05-default-deny-ingress/default-deny-ingress.yaml
              05-default-deny-ingress/allow-testpod-to-frontend.yaml
  - Concepto: podSelector: {} = aplica a todos los pods del namespace
  - Patrón: un manifiesto bloquea todo el namespace, luego se abren excepciones aditivas
  - Aprendizaje: policies son aditivas — no se reemplazan, se acumulan
                 kubectl run asigna label run: automáticamente
                 --labels asigna el label que tú elijas
  - Prueba: test-pod→frontend ✅ / test-pod→backend ❌ (default deny activo)

LAB 06 — Default Deny Egress
  - Archivos: 06-default-deny-egress/default-deny-egress.yaml
              06-default-deny-egress/allow-egress-dns.yaml
  - Concepto: sin egress al puerto 53 el pod pierde DNS completamente
  - Aprendizaje: DNS es egress — siempre incluir bloque puerto 53 UDP+TCP
                 nginx no tiene herramientas de red (nslookup, curl)
                 nicolaka/netshoot es la imagen recomendada para debugging de red
  - Prueba: nslookup bloqueado ❌ / tras allow-egress-dns nslookup ✅

LAB 07 — Default Deny All (Ingress + Egress)
  - Archivos: 07-default-deny-all/default-deny-all.yaml
              07-default-deny-all/01-allow-egress-dns.yaml
              07-default-deny-all/02-allow-ingress-to-frontend.yaml
              07-default-deny-all/03-allow-frontend-to-backend.yaml
              07-default-deny-all/04-allow-ingress-to-backend.yaml
  - Concepto: patrón de producción real — deny todo, allow explícito por relación
  - Aprendizaje: policyTypes con Ingress + Egress en un solo manifiesto
                 egress usa to: / ingress usa from:
                 ports va al mismo nivel que to:/from:, no dentro con guión separado
                 un archivo por relación = más granular y mantenible
  - Arquitectura implementada:
      todos los pods → DNS ✅
      cualquier pod → frontend ✅
      frontend → backend puerto 80 ✅
      frontend → ingress backend ✅
      resto → backend ❌

CONCEPTOS CLAVE CONSOLIDADOS
─────────────────────────────
- Default Deny = política más restrictiva, estándar en producción
- Least Privilege aplicado a red: desconfía de todo, permite solo lo necesario
- NetworkPolicies son aditivas — varias policies sobre el mismo pod se suman
- podSelector: {} = todos los pods del namespace (no ninguno)
- Diferencia ingress/egress en YAML:
    ingress: from: podSelector   (quién puede ENTRAR)
    egress:  to:   podSelector   (a quién puede SALIR)
- ports siempre al mismo nivel que to:/from:, nunca anidado con guión propio
- Contexto kubectl ≠ Namespace:
    contexto = perfil de conexión (cluster + usuario)
    namespace = espacio lógico dentro del cluster
- kubectx/kubens: herramienta para cambiar contexto y namespace rápidamente

TEORÍA DEVOPS CULTURE COMPLETADA
─────────────────────────────
- Bloque 1: Qué es DevOps, DevOps vs SRE, app repo vs config repo
- Bloque 2: Criterios de selección de herramientas, categorías del stack
- Bloque 3: CI vs CD, Continuous Delivery vs Deployment, DORA Metrics, baseline
- Bloque 4: Escenarios — reemplazar plataformas, medir éxito, deuda técnica

PENDIENTE PRÓXIMA SESIÓN
─────────────────────────────
- Lab 08: NetworkPolicy aplicada a wellness-ops (postgres isolation)
- Implementar Continuous Deployment en wellness-ops:
    automatizar commit de tag al repo GitOps desde pipeline CI
    comparar con Continuous Delivery actual
- Teoría: Linux, Git, o Containers según prioridad
- Simulación de entrevista cuando se acumulen suficientes bloques
- Fijar IP de kind-lab por MAC en router (pendiente de sesión anterior)

═══════════════════════════════════════════════════════════

═══════════════════════════════════════════════════════════
README — Sesión 11/04/2026
═══════════════════════════════════════════════════════════

INFRAESTRUCTURA
─────────────────────────────
Cluster Kind recreado con 2 workers y port mappings 80/443
Calico CNI reinstalado
Ingress Controller nginx instalado

Kind cluster config:
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    extraPortMappings:
    - containerPort: 80
      hostPort: 80
    - containerPort: 443
      hostPort: 443
  - role: worker
    labels:
      node-type: general
  - role: worker
    labels:
      node-type: gpu

Comandos cluster:
kind delete cluster --name calico-lab
kind create cluster --name calico-lab --config ~/k8s-labs/kind-cluster.yaml
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/calico.yaml
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml

─────────────────────────────
LAB 09 — NetworkPolicy Ingress/Egress labels y namespaceSelector
─────────────────────────────
Escenario:
- frontend puede acceder a backend (mismo namespace)
- prometheus en monitoring puede acceder a backend (cross-namespace)
- frontend solo puede hacer egress hacia backend
- Nadie más puede acceder a backend

Conceptos clave:
- podSelector + namespaceSelector en misma regla = AND
- podSelector + namespaceSelector en reglas separadas = OR
- Egress bloquea DNS — necesitas permitir puerto 53 UDP
- Nombre corto solo resuelve en mismo namespace
- Cross-namespace requiere FQDN: backend-svc.default.svc.cluster.local

Comandos:
kubectl expose pod backend --port=80 --name=backend-svc
kubectl expose pod frontend --port=80 --name=frontend-svc
kubectl exec test-pod -- nslookup backend-svc
kubectl exec prometheus -n monitoring -- curl -s --max-time 5 http://backend-svc.default.svc.cluster.local
kubectl delete networkpolicy --all -n default
kubectl delete networkpolicy --all -n monitoring

Archivos:
- network-policies/09-ingress-egress-labels/policy.yaml

─────────────────────────────
LAB 10 — Ingress avanzado path routing
─────────────────────────────
Escenario:
- / → frontend-svc
- /api → backend-svc

Conceptos clave:
- ingressClassName: nginx selecciona qué controller gestiona el Ingress
- rewrite-target: / reescribe la ruta antes de mandarla al backend
- Sin Service no hay resolución DNS, pods solos no resuelven por nombre
- EXTERNAL-IP pending en Kind sin MetalLB — usar NodePort para labs
- Ingress Controller corre como Deployment 1 réplica, no en todos los nodos
- Port mapping Kind solo funciona si el controller está en control-plane
- admission controller valida sintaxis del Ingress antes de aplicarlo

Comandos:
kubectl get ingress
kubectl get svc -n ingress-nginx
curl -s http://172.18.0.2:32403/
curl -s http://172.18.0.2:32403/api

Archivos:
- network-policies/10-ingress-advanced/ingress-path.yaml

─────────────────────────────
LAB TAINTS 01 — NoSchedule y NoExecute
─────────────────────────────
Escenario:
- calico-lab-worker2 simula nodo GPU
- Pod sin toleration no puede schedulear en worker2
- Pod con toleration sí puede schedulear en worker2
- NoExecute expulsa pods existentes sin toleration

Conceptos clave:
- Taint se aplica al nodo, toleration al pod
- NoSchedule: bloquea pods nuevos, no toca existentes
- NoExecute: bloquea pods nuevos + expulsa existentes
- Pod standalone muerto por NoExecute no se recupera
- Deployment/ReplicaSet recrearía el pod en otro nodo disponible
- Orden agresividad: PreferNoSchedule < NoSchedule < NoExecute

Comandos:
kubectl taint node calico-lab-worker2 gpu=true:NoSchedule
kubectl describe node calico-lab-worker2 | grep Taints
kubectl taint node calico-lab-worker2 gpu=true:NoSchedule-

Archivos:
- taints-tolerations/01-basic-taint/pod-no-toleration.yaml
- taints-tolerations/01-basic-taint/pod-with-toleration.yaml

─────────────────────────────
LAB TAINTS 02 — PreferNoSchedule
─────────────────────────────
Escenario:
- PreferNoSchedule en worker2
- Pod sin toleration va a worker porque hay nodo sin taint disponible
- Con ambos nodos tainteados el pod va a worker2 igualmente
- Comportamiento inesperado: pod fue a worker2 con worker sin taints — pendiente investigar

Conceptos clave:
- PreferNoSchedule es soft, no bloquea, solo sugiere
- Si no hay nodo sin taint disponible schedula en nodo tainteado
- El scheduler puede ignorarlo por balanceo de recursos

Comandos:
kubectl taint node calico-lab-worker2 gpu=true:PreferNoSchedule
kubectl taint node calico-lab-worker gpu=true:PreferNoSchedule
kubectl taint node calico-lab-worker2 gpu=true:PreferNoSchedule-
kubectl taint node calico-lab-worker gpu=true:PreferNoSchedule-

Archivos:
- taints-tolerations/02-prefer-no-schedule/pod-no-toleration.yaml

─────────────────────────────
PENDIENTE DE LABS
─────────────────────────────
- Taints: investigar scheduling inesperado lab 02
- Node Affinity
- Ingress avanzado: host routing, TLS, rate limiting
- EndpointSlices
- Troubleshooting DNS
- Control de egress tipo enterprise
- Continuous Deployment en wellness-ops

─────────────────────────────
COMMITS PENDIENTES
─────────────────────────────
git add .
git commit -m "feat: Labs 09 NetworkPolicy labels + Lab 10 Ingress + Labs Taints 01-02"
git push origin main

─────────────────────────────
NOTAS IMPORTANTES
─────────────────────────────
- Sleep pods expiran — recrear: kubectl run test-pod --image=nicolaka/netshoot --restart=Never -- sleep 7200
- NetworkPolicies interfieren entre labs — limpiar: kubectl delete networkpolicy --all -n <namespace>
- kind NodePort accesible solo desde dentro de la VM
- IP kind-lab puede cambiar si router reasigna DHCP — pendiente fijar por MAC
- Port mappings 80/443 activos pero Ingress Controller en worker2, no control-plane
- Eliminar taint: kubectl taint node <nodo> <key>=<value>:<efecto>-
═══════════════════════════════════════════════════════════

                          NODE AFFINITY

Aquí el bloque de documentación:

```
═══════════════════════════════════════════════════════════
CONTEXTO SESIÓN — Para continuar
Fecha: 11/04/2026
═══════════════════════════════════════════════════════════

INFRAESTRUCTURA ACTIVA
─────────────────────────────
- VM kind-lab: usuario1@192.168.1.26 (Debian 12, Bridged)
- VS Code SSH configurado: Host kind-lab
- Cluster: kind-calico-lab (1 control-plane + 2 workers, Calico CNI)
  - calico-lab-control-plane: 172.18.0.3
  - calico-lab-worker (node-type=general): 172.18.0.x
  - calico-lab-worker2 (node-type=gpu): 172.18.0.x
- Ingress Controller: ingress-nginx instalado en calico-lab-worker2
- Repo labs: github.com/luisrodvilladaorg/k8s-labs

ESTADO DEL CLUSTER
─────────────────────────────
- Pods corriendo: ninguno relevante (limpiados al final de cada lab)
- Taints activos: ninguno activo (labs de taints completados)
- NetworkPolicies: ninguna activa
- Services: ninguno activo

KIND CLUSTER CONFIG
─────────────────────────────
- Archivo: ~/k8s-labs/kind-cluster.yaml
- Port mappings: 80 y 443 en control-plane
- Workers con labels: node-type=general, node-type=gpu

LABS COMPLETADOS HOY
─────────────────────────────
NetworkPolicy:
  ✅ Lab 09 — Ingress/Egress entre labels y namespaceSelector
    - podSelector + namespaceSelector combinados
    - Egress DNS puerto 53 UDP
    - FQDN entre namespaces
Services:
  ✅ Lab 10 — Ingress avanzado path routing
    - ingressClassName, rewrite-target
    - NodePort workaround Kind sin MetalLB
Taints/Tolerations:
  ✅ Lab 01 — NoSchedule + NoExecute
    - Pod standalone muerto por NoExecute
    - Toleration correcta schedula en nodo tainteado
  ✅ Lab 02 — PreferNoSchedule
    - Comportamiento soft, schedula en nodo tainteado si no hay alternativa
Node Affinity:
  ✅ Lab 01 — requiredDuringSchedulingIgnoredDuringExecution
    - Pod forzado a nodo con node-type=gpu (calico-lab-worker2)
    - Pod con valor inexistente (tpu) quedó en Pending
    - Mensaje: "0/3 nodes are available: 2 node(s) didn't match Pod's node affinity/selector"
    - Archivos: node-affinity/lab01-required.yaml, node-affinity/lab01-pending.yaml
  ✅ Lab 02 — preferredDuringSchedulingIgnoredDuringExecution
    - Pod prefiere node-type=gpu pero scheduler priorizó balance de carga
    - Con weight=100 el scheduler siguió mandando al worker1
    - Causa: ingress-nginx en worker2 lo hace ver más cargado
    - Lección: preferred es sugerencia, no garantía
    - Archivo: node-affinity/lab02-preferred.yaml
  ✅ Lab 03 — required + preferred combinados
    - required filtra nodos elegibles (node-type=gpu)
    - preferred puntúa entre elegibles (region=us-east, inexistente en cluster)
    - Pod fue a calico-lab-worker2 por el required
    - Flujo scheduler: 1) filtrar por required → 2) puntuar por preferred → 3) schedular
    - Archivo: node-affinity/lab03-combined.yaml

CONCEPTOS CLAVE — Node Affinity
─────────────────────────────
- requiredDuringScheduling → obligatorio, sin match = Pending
- preferredDuringScheduling → sugerencia, sin match = schedula igual
- IgnoredDuringExecution → si el label del nodo cambia después, el pod no se mueve
- weight: 1-100 → puntuación para comparar múltiples reglas preferred
- operator In → el label debe tener uno de los valores listados
- Otros operators: NotIn, Exists, DoesNotExist, Gt, Lt
- nodeSelectorTerms → OR lógico entre términos
- matchExpressions → AND lógico dentro de un término

COMANDOS USADOS — Node Affinity
─────────────────────────────
# Ver labels de nodos
kubectl get nodes --show-labels

# Aplicar manifiestos
kubectl apply -f node-affinity/lab01-required.yaml
kubectl apply -f node-affinity/lab01-pending.yaml
kubectl apply -f node-affinity/lab02-preferred.yaml
kubectl apply -f node-affinity/lab03-combined.yaml

# Ver pods con nodo asignado
kubectl get pods -o wide
kubectl get pods -o wide --all-namespaces | grep worker

# Ver por qué un pod está en Pending
kubectl describe pod pod-required-no-match

# Limpiar pods
kubectl delete pod pod-required-affinity pod-required-no-match
kubectl delete pod pod-combined-affinity pod-preferred-affinity

PENDIENTE DE LABS
─────────────────────────────
- Node Affinity:
  - Pod Affinity / Anti-Affinity (afinidad entre pods)
- Ingress avanzado: host routing, TLS, rate limiting
- EndpointSlices
- Troubleshooting DNS 🐛
- Control de egress tipo enterprise
- Continuous Deployment en wellness-ops

COMMITS PENDIENTES
─────────────────────────────
- k8s-labs: Labs 09, 10, taints 01-02, node-affinity 01-03
  git add .
  git commit -m "feat: Labs 09 NetworkPolicy + Lab 10 Ingress + Taints 01-02 + NodeAffinity 01-03"
  git push origin main

TEORIA PENDIENTE
─────────────────────────────
- Linux (5 bloques)
- Git
- CI/CD técnico
- Kubernetes

NOTAS IMPORTANTES
─────────────────────────────
- Sleep pods expiran — recrear con:
  kubectl run test-pod --image=nicolaka/netshoot --restart=Never -- sleep 7200
- NetworkPolicies de labs anteriores interfieren — limpiar antes de cada lab:
  kubectl delete networkpolicy --all -n <namespace>
- kind NodePort accesible solo desde dentro de la VM (172.18.0.x)
- IP kind-lab puede cambiar si router reasigna DHCP — pendiente fijar por MAC
- Port mappings 80/443 activos en nuevo cluster pero Ingress Controller
  corre en worker2, no en control-plane — port mapping no funciona aún
- Eliminar taint: kubectl taint node <nodo> <key>=<value>:<efecto>-
- preferred no garantiza scheduling en nodo deseado si el scheduler
  prioriza balance de carga — usar required para garantizar
═══════════════════════════════════════════════════════════
```