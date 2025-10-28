# 👨‍💻 Laboratorios de Alta Disponibilidad (HA) y Failover en Balanceadores de Carga

Este repositorio extiende el laboratorio base de balanceo de carga, enfocándose en HA y Failover. Usamos dos instancias de HAProxy en active-passive, gestionadas por Keepalived para una VIP (172.28.0.100). Si el primario falla, el backup asume la VIP en ~1-2 segundos.

**Competencias Desarrolladas:**
- Implementar redundancia con VRRP para cero downtime.
- Simular fallos y medir tiempo de recuperación.
- Monitorear estados con logs y pings.
- Optimizar para producción: Health checks integrados.

## 1. Prerrequisitos
- Completa el lab anterior (`lb-sre-labs`).
- Copia `backends/` a este repo.
- VM Rocky Linux 9 con Docker (ver lab anterior).
- Clona: `git clone https://github.com/tu-usuario/lb-sre-ha-labs.git && cd lb-sre-ha-labs`

## 2. Comandos Base
| Comando | Descripción |
|---------|-------------|
| `docker compose up -d` | Inicia el clúster HA. |
| `docker compose down` | Detiene todo. |
| `curl -s 172.28.0.100:80 | grep SERVER` | Accede vía VIP (desde dentro de la VM o host si mapeado). |
| `docker compose logs keepalived-master` | Monitorea estado VRRP. |

**Nota:** La VIP es interna a la red Docker. Para acceder desde host, usa `docker exec` o expón puertos (agrega `ports: - "8080:80"` a haproxy-master y ajusta).

## 3. Configuración HA
- **Active-Passive:** HAProxy-master (con Keepalived-master) tiene prioridad alta; maneja tráfico vía VIP.
- **Failover:** Keepalived detecta fallos (e.g., si HAProxy-master cae) y transfiere VIP al backup.
- **Health Checks:** HAProxy chequea backends cada 2s.

## 4. Laboratorio: Simulación de HA y Failover
### 🧪 Lab 4.1: Verificar HA Inicial
1. Inicia: `docker compose up -d`
2. Monitorea VIP: `watch -n 1 "docker exec -it keepalived-master ip addr show | grep 172.28.0.100"`
   - Debe aparecer en master (no en backup).
3. Prueba tráfico: `watch -n 0.5 "curl -s 172.28.0.100:80 | grep SERVER"`
   - Distribución Least Response Time.

### 🧪 Lab 4.2: Simular Failover
1. Falla primario: `docker stop haproxy-master`
2. Observa logs: `docker compose logs keepalived-backup`
   - Debe loguear "Became master".
3. Verifica VIP: `watch -n 1 "docker exec -it keepalived-backup ip addr show | grep 172.28.0.100"`
   - Ahora en backup.
4. Prueba tráfico: `curl -s 172.28.0.100:80 | grep SERVER`
   - Tráfico continúa sin interrupción (failover ~1s).
5. Recupera: `docker start haproxy-master`
   - Master reclaima VIP (preemptivo por prioridad).

### 🧪 Lab 4.3: Carga y Resiliencia
1. Genera carga: `ab -n 1000 -c 50 http://172.28.0.100:80/`
2. Durante carga, simula fallo en un backend: `docker stop web1`
   - HAProxy lo detecta y redirige a web2/web3.
3. Monitorea: `docker compose logs haproxy-backup | grep health`
   - Ver checks fallidos.

## 5. Finalización y Evaluación
- Detén: `docker compose down`
- **Tarea:** Mide tiempo de failover (usa `time` con curls durante simulación). ¿Cómo integrarías esto con monitoring (e.g., Prometheus)? ¿Diferencias con cloud-native (e.g., AWS ELB HA)?
- **Extensión:** Agrega active-active con DNS RR o layer-4 LB frontal.

¡Simulen fallos y observen la magia de la resiliencia! Este setup es base para Kubernetes o cloud. ¿Dudas en configuración, o quieres simular un fallo específico? ¡Continuemos!