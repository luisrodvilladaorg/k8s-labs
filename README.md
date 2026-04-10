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