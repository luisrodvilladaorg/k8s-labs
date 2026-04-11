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