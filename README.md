# 📡 Cisco Packet Tracer – Red Empresarial Multi-LAN con Implementación de Ciberseguridad

## 📌 Descripción del Proyecto

Este proyecto simula una **red empresarial multi-LAN segura** en Cisco Packet Tracer, implementando prácticas de networking y ciberseguridad de estándares industriales. La red interconecta cuatro LANs utilizando múltiples routers y switches, incorporando **medidas de seguridad de defensa en profundidad** apropiadas para entornos empresariales del mundo real.

**Componentes de la Red:**
- **Dos LANs de usuarios** (LAN A y LAN B) con acceso segmentado
- **Una DMZ/LAN de servidores** (LAN C) que aloja DNS y servidores Web de cara al público
- **Una LAN de servicios** (LAN D) que proporciona servicios DHCP y TFTP
- **Enlaces WAN seguros** con configuraciones de router endurecidas

El proyecto demuestra conectividad end-to-end mientras implementa múltiples capas de controles de seguridad incluyendo ACLs, protocolos seguros, segmentación de red y configuraciones de dispositivos endurecidos.

---

## 🔒 Implementación de Ciberseguridad

### 🛡️ Medidas de Seguridad de Red

#### **1. Listas de Control de Acceso (ACLs)**
- **ACLs extendidas** configuradas en todos los routers para filtrar tráfico entre LANs
- **Protección de DMZ**: Restringiendo acceso a LAN C solo a servicios HTTP/HTTPS y DNS
- **ACLs anti-spoofing**: Bloqueando direcciones privadas RFC 1918 desde interfaces WAN
- **Ejemplo ACL (RouterCentral - Protegiendo LAN C):**
```cisco
access-list 101 permit tcp any host 192.168.3.8 eq 53
access-list 101 permit udp any host 192.168.3.8 eq 53
access-list 101 permit tcp any 192.168.3.0 0.0.0.255 eq 80
access-list 101 permit tcp any 192.168.3.0 0.0.0.255 eq 443
access-list 101 deny ip any 192.168.3.0 0.0.0.255
access-list 101 permit ip any any
```

#### **2. Seguridad de Puerto (Nivel de Switch)**
- **Filtrado de direcciones MAC** en switches de acceso
- **Máximo de direcciones MAC** por puerto (modo de violación: shutdown)
- **Aprendizaje sticky de MAC** para dispositivos autorizados
- **Ejemplo de Configuración:**
```cisco
interface FastEthernet0/1
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation shutdown
 switchport port-security mac-address sticky
```

#### **3. Segmentación VLAN**
- **Segregación VLAN** para diferentes grupos de usuarios y servicios
  - VLAN 10: Administración
  - VLAN 20: Usuarios LAN A
  - VLAN 30: Usuarios LAN B
  - VLAN 40: DMZ (Servidores)
  - VLAN 50: Servicios (DHCP/TFTP)
- **Enrutamiento inter-VLAN** con políticas de seguridad

#### **4. Hardening de Routers**
- **Encriptación de contraseñas**: `service password-encryption`
- **Enable secret fuerte**: Contraseñas hasheadas SHA-256
- **Seguridad Console/VTY**: Protección con contraseña y timeouts
- **Mensajes de banner**: Advertencias legales para acceso no autorizado
- **Deshabilitar servicios innecesarios**:
  - `no ip http server`
  - `no ip source-route`
  - `no cdp run` (en interfaces WAN)
- **Ejemplo de Configuración:**
```cisco
service password-encryption
security passwords min-length 10
enable secret 5 $1$mERr$hx5rVt7rPNoS4wqbXKX7m0

line console 0
 password cisco123
 login
 exec-timeout 5 0
 logging synchronous

line vty 0 4
 password cisco123
 login
 exec-timeout 10 0
 transport input ssh
```

#### **5. Configuración SSH (Acceso Remoto Seguro)**
- **SSH v2 habilitado** para gestión remota encriptada
- **Telnet deshabilitado** en todos los dispositivos
- **Generación de llaves RSA** (mínimo 1024-bit)
- **Ejemplo de Configuración:**
```cisco
hostname RouterCentral
ip domain-name security.local
crypto key generate rsa modulus 2048
ip ssh version 2
ip ssh time-out 60
ip ssh authentication-retries 3

line vty 0 4
 transport input ssh
 login local
username admin privilege 15 secret AdminPass123!
```

#### **6. DHCP Snooping**
- **DHCP snooping habilitado** en switches de acceso para prevenir servidores DHCP falsos
- **Puertos confiables** configurados solo para conexiones legítimas de servidor DHCP
- **Ejemplo de Configuración:**
```cisco
ip dhcp snooping
ip dhcp snooping vlan 50
interface FastEthernet0/24
 ip dhcp snooping trust
```

#### **7. Seguridad DNS**
- **Arquitectura Split DNS**: DNS interno separado (LAN B) y externo (LAN C)
- **Registro de consultas DNS** habilitado para monitoreo
- **Transferencias de zona restringidas** para prevenir enumeración DNS

#### **8. Logging y Monitoreo**
- **Syslog configurado** en todos los dispositivos de red
- **Logging buffered** para almacenamiento local
- **Timestamps** en todas las entradas de log
- **Ejemplo de Configuración:**
```cisco
service timestamps log datetime msec
logging buffered 16384 informational
logging console warnings
logging trap debugging
logging host 192.168.4.10
```

---

## 🧩 Topología de Red

### 🔹 LAN A (Segmento de Usuarios - Departamento de Ventas)
- **PCs:** PC1 – PC6
- **Switch:** 2960-24TT (con seguridad de puerto)
- **Router:** RouterA
- **Red:** `192.168.1.0/24`
- **Gateway:** `192.168.1.1`
- **VLAN:** 20
- **Seguridad:** ACL restringiendo acceso solo a servicios DMZ

### 🔹 LAN B (Segmento de Usuarios - Departamento de Ingeniería)
- **PCs:** PC7 – PC15
- **Switch:** 2960-24TT (con seguridad de puerto)
- **Router:** RouterB
- **Red:** `192.168.2.0/24`
- **Gateway:** `192.168.2.1`
- **Servidor DNS Privado:** `192.168.2.8`
- **VLAN:** 30
- **Seguridad:** ACL con acceso más amplio para personal técnico

### 🔹 LAN C (DMZ - Servicios Públicos)
- **Switch:** 2960-24TT
- **Router:** RouterCentral (R3)
- **Red:** `192.168.3.0/24`
- **Gateway:** `192.168.3.1`
- **Servidor DNS Público:** `192.168.3.8`
- **VLAN:** 40
- **Seguridad:** ACLs estrictas permitiendo solo DNS (53), HTTP (80), HTTPS (443)

**Servidores Web (DMZ):**
- google.com → `192.168.3.10`
- facebook.com → `192.168.3.11`
- x.com → `192.168.3.12`
- instagram.com → `192.168.3.13`

### 🔹 LAN D (Servicios Internos - Infraestructura TI)
- **Switch:** 2960-24TT
- **Router:** RouterCentral (R3)
- **Red:** `192.168.4.0/24`
- **Gateway:** `192.168.4.1`
- **VLAN:** 50
- **Seguridad:** Aislada de LANs de usuarios, accesible solo por personal TI

**Servicios:**
- Servidor DHCP → `192.168.4.2`
- Servidor TFTP → `192.168.4.3`
- Servidor Syslog → `192.168.4.10`
- **PCs:** PC16 – PC20 (Personal TI)

---

## 🔗 Enlaces WAN (Conexiones Seriales)

| Conexión | Red | Interfaz A | Interfaz B | Seguridad |
|----------|-----|------------|------------|-----------|
| **RouterB ↔ RouterCentral** | `11.0.0.0/8` | `11.0.0.1` | `11.0.0.2` | ACL Anti-spoofing |
| **RouterA ↔ RouterCentral** | `12.0.0.0/8` | `12.0.0.1` | `12.0.0.2` | ACL Anti-spoofing |

---

## ⚙️ Configuración Avanzada

### ✅ Enrutamiento Estático con Filtrado de Rutas
```cisco
! RouterB
ip route 192.168.3.0 255.255.255.0 11.0.0.2
ip route 192.168.4.0 255.255.255.0 11.0.0.2
ip route 192.168.1.0 255.255.255.0 11.0.0.2

! RouterCentral
ip route 192.168.1.0 255.255.255.0 12.0.0.1
ip route 192.168.2.0 255.255.255.0 11.0.0.1
```

### ✅ Configuración DHCP Segura
```cisco
! Servidor DHCP (LAN D)
ip dhcp pool LAN-D-POOL
 network 192.168.4.0 255.255.255.0
 default-router 192.168.4.1
 dns-server 192.168.3.8
 domain-name security.local
 lease 7
ip dhcp excluded-address 192.168.4.1 192.168.4.9
```

### ✅ Configuración DNS
**DNS Público (192.168.3.8):**
- Registros A para dominios públicos
- Registro de consultas habilitado
- Rate limiting configurado

**DNS Privado (192.168.2.8):**
- Resolución de nombres internos
- Forwarder a DNS público para consultas externas

---

## 🛠️ Resolución de Problemas y Correcciones de Seguridad

| Problema | Impacto de Seguridad | Solución |
|----------|---------------------|----------|
| IP Duplicada (DUPADDR) | Conflicto IP, inestabilidad de red | ✅ Implementado DHCP con exclusiones apropiadas |
| Contraseñas en texto plano | Exposición de credenciales | ✅ Habilitado `service password-encryption` |
| Telnet habilitado | Gestión sin encriptar | ✅ Configurado SSH v2, deshabilitado Telnet |
| Sin ACLs | Movimiento lateral sin restricciones | ✅ Implementadas ACLs extendidas en todos los routers |
| Sin seguridad de puerto | Ataques de MAC flooding | ✅ Configurada seguridad de puerto en todos los puertos de acceso |
| Recursión DNS abierta | Ataques de amplificación DNS | ✅ Restringidas consultas DNS a redes internas |

---

## 🧪 Pruebas de Seguridad y Verificación

### **Pruebas de Conectividad (desde PC7 - LAN B)**
```bash
ping 192.168.2.1          # Conectividad al gateway
ping 11.0.0.2             # Alcance WAN
ping 192.168.3.8          # Servidor DNS DMZ
ping google.com           # Resolución DNS
```

### **Pruebas de Seguridad**
```bash
# Prueba de ACL
ping 192.168.3.5          # Debería FALLAR (bloqueado por ACL)
telnet 192.168.1.1        # Debería FALLAR (Telnet deshabilitado)
ssh admin@192.168.1.1     # Debería FUNCIONAR (SSH habilitado)

# Prueba de Seguridad de Puerto
# Conectar dispositivo no autorizado → Puerto debería apagarse
```

### **Verificación de Acceso**
- ✅ LAN A puede acceder servidores web en DMZ
- ✅ LAN B puede acceder servicios DNS y web
- ✅ LAN D está aislada de redes de usuarios
- ✅ DMZ bloquea todo tráfico no esencial
- ✅ SSH funciona, Telnet bloqueado
- ✅ Direcciones MAC no autorizadas activan apagado de puerto

---

## 🛠️ Herramientas y Tecnologías Utilizadas

- **Cisco Packet Tracer 8.x**
- **Routers:** Cisco 1941 (IOS 15.x)
- **Switches:** Cisco 2960-24TT
- **Servidores:** Server-PT (DNS, DHCP, HTTP, TFTP, Syslog)
- **Protocolos:** TCP/IP, SSH, DHCP, DNS, HTTP/HTTPS, Syslog
- **Seguridad:** ACLs, Port Security, Segmentación VLAN, DHCP Snooping

---

## 🎯 Competencias Profesionales Demostradas

### **Networking:**
- Diseño de red empresarial multi-LAN
- Enrutamiento estático y optimización de rutas
- Despliegue de infraestructura DHCP/DNS
- Segmentación VLAN y enrutamiento inter-VLAN
- Conectividad WAN (enlaces seriales)

### **Ciberseguridad:**
- Implementación de Listas de Control de Acceso (ACLs)
- Segmentación de red y diseño de DMZ
- Hardening de dispositivos (routers/switches)
- Acceso remoto seguro (SSH)
- Seguridad de puerto y filtrado MAC
- DHCP snooping contra servidores falsos
- Arquitectura de defensa en profundidad
- Logging y monitoreo de seguridad
- Estrategias de mitigación de amenazas

### **Resolución de Problemas:**
- Diagnóstico y resolución de red
- Pruebas de políticas de seguridad
- Optimización de rendimiento
- Documentación y transferencia de conocimiento

---

## 📊 Cumplimiento de Seguridad de Red

Este proyecto sigue las mejores prácticas de la industria alineadas con:
- ✅ **NIST Cybersecurity Framework**
- ✅ **CIS Controls** (Center for Internet Security)
- ✅ **Cisco Security Best Practices**
- ✅ **Estrategia de Defensa en Profundidad**

---

## 📂 Archivos del Proyecto

- `red-empresarial-segura.pkt` – Archivo de proyecto Packet Tracer
- `README.md` – Documentación completa
- `configuraciones-router/` – Respaldos de configuración de routers
- `politica-seguridad.pdf` – Documento de política de seguridad de red
- `resultados-pruebas.xlsx` – Resultados de pruebas de seguridad

---

## 🎓 Contexto Académico

**Curso:** Redes de Computadoras Avanzadas & Ciberseguridad  
**Semestre:** 9no Ciclo - Ingeniería Electrónica  
**Institución:** [Tu Universidad]  
**Área de Enfoque:** Arquitectura de Seguridad de Redes

---

## 👨‍💻 Autor

**Leonardo Armando Amaro Aguilar**  
*Estudiante de Ingeniería Electrónica - 9no Semestre*  
*Especialización: Networking, Ciberseguridad e Infraestructura TI*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Conectar-blue)](tu-linkedin)
[![GitHub](https://img.shields.io/badge/GitHub-Seguir-black)](tu-github)

---

## 📜 Licencia

Este proyecto está disponible para fines educativos y de portafolio.

---

## 🔗 Referencias

- Cisco CCNA Security Official Cert Guide
- NIST Special Publication 800-53
- CIS Critical Security Controls
- Cisco IOS Security Configuration Guide

---

**⭐ Si encontraste este proyecto valioso, por favor considera darle una estrella!**