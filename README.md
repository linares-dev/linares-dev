<p align="center">
  <img src="banner.png" width="100%" alt="DEATHKWONDO"><img src="profile.png" width="100%" alt="Alejandro Linares Molina — Sistemas, Redes y Soporte IT">
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=18&pause=1400&color=FF2A2A&center=true&vCenter=true&width=520&lines=%24+sudo+%21%21;it%27s+always+DNS;0xDEADBEEF;halt+and+catch+fire" alt="typing">
</p>

<p align="center">
  <a href="https://linares-dev.alel44502.workers.dev/"><img src="https://img.shields.io/badge/WEB-linares--dev-FF2A2A?style=for-the-badge&labelColor=0d0d0d" alt="Web"></a>
  <a href="mailto:alel44502@gmail.com"><img src="https://img.shields.io/badge/EMAIL-alel44502%40gmail.com-FF2A2A?style=for-the-badge&labelColor=0d0d0d" alt="Email"></a>
  <img src="https://img.shields.io/badge/LOC-Barcelona-FF2A2A?style=for-the-badge&labelColor=0d0d0d" alt="Barcelona">
</p>

---

### `> whoami`

Técnico superior en **Administración de Sistemas Informáticos en Red (ASIR)**, con experiencia en **soporte N1-N2** en un entorno educativo y un proyecto propio de infraestructura completa: VPN site-to-site, directorio LDAP, correo, monitorización y seguridad.

Busco incorporarme a un **equipo de sistemas o soporte IT** para crecer en la administración de infraestructuras.

### `> ls /stack`

| | |
|---|---|
| `REDES` | ![TCP/IP](https://img.shields.io/badge/TCP%2FIP-0d0d0d?style=flat-square) ![VLAN](https://img.shields.io/badge/VLAN-0d0d0d?style=flat-square) ![VPN IPsec](https://img.shields.io/badge/VPN%20IPsec-0d0d0d?style=flat-square) ![NAT/PAT](https://img.shields.io/badge/NAT%2FPAT-0d0d0d?style=flat-square) ![MikroTik](https://img.shields.io/badge/MikroTik-0d0d0d?style=flat-square&logo=mikrotik&logoColor=FF2A2A) |
| `SISTEMAS` | ![Ubuntu](https://img.shields.io/badge/Ubuntu-0d0d0d?style=flat-square&logo=ubuntu&logoColor=FF2A2A) ![Debian](https://img.shields.io/badge/Debian-0d0d0d?style=flat-square&logo=debian&logoColor=FF2A2A) ![Windows](https://img.shields.io/badge/Windows-0d0d0d?style=flat-square) |
| `SERVICIOS` | ![BIND9](https://img.shields.io/badge/BIND9-0d0d0d?style=flat-square) ![DHCP](https://img.shields.io/badge/DHCP-0d0d0d?style=flat-square) ![OpenLDAP](https://img.shields.io/badge/OpenLDAP-0d0d0d?style=flat-square) ![FreeRADIUS](https://img.shields.io/badge/FreeRADIUS-0d0d0d?style=flat-square) ![NFS](https://img.shields.io/badge/NFS-0d0d0d?style=flat-square) ![Postfix/Dovecot](https://img.shields.io/badge/Postfix%2FDovecot-0d0d0d?style=flat-square) ![Nginx](https://img.shields.io/badge/Nginx-0d0d0d?style=flat-square&logo=nginx&logoColor=FF2A2A) |
| `DATOS` | ![MySQL](https://img.shields.io/badge/MySQL-0d0d0d?style=flat-square&logo=mysql&logoColor=FF2A2A) ![Access](https://img.shields.io/badge/MS%20Access-0d0d0d?style=flat-square) |
| `MONITORIZACIÓN` | ![Prometheus](https://img.shields.io/badge/Prometheus-0d0d0d?style=flat-square&logo=prometheus&logoColor=FF2A2A) ![Grafana](https://img.shields.io/badge/Grafana-0d0d0d?style=flat-square&logo=grafana&logoColor=FF2A2A) |
| `SEGURIDAD` | ![Nmap](https://img.shields.io/badge/Nmap-0d0d0d?style=flat-square) ![Wireshark](https://img.shields.io/badge/Wireshark-0d0d0d?style=flat-square&logo=wireshark&logoColor=FF2A2A) ![Kali Linux](https://img.shields.io/badge/Kali%20Linux-0d0d0d?style=flat-square&logo=kalilinux&logoColor=FF2A2A) |
| `SCRIPTING` | ![Bash](https://img.shields.io/badge/Bash-0d0d0d?style=flat-square&logo=gnubash&logoColor=FF2A2A) |
| `HERRAMIENTAS` | ![Jira](https://img.shields.io/badge/Jira-0d0d0d?style=flat-square&logo=jira&logoColor=FF2A2A) ![Intune](https://img.shields.io/badge/MS%20Intune-0d0d0d?style=flat-square) ![Word](https://img.shields.io/badge/Word-0d0d0d?style=flat-square) ![Excel](https://img.shields.io/badge/Excel-0d0d0d?style=flat-square) |

### `> cat /proyectos/asir-ong`

**Proyecto final ASIR — Infraestructura TI para una ONG.** Sede central y sucursal unidas por VPN IPsec site-to-site; correo, WiFi y VPN validan contra el mismo OpenLDAP.

```mermaid
flowchart LR
  subgraph SEDE["SEDE CENTRAL"]
    direction TB
    subgraph LAN["LAN"]
      LDAP["OpenLDAP<br/>identidad única"]
      DNS1["BIND9 maestro"]
      DHCP["ISC DHCP"]
      DATA["MySQL · NFS<br/>carpetas por dpto."]
      MON["Prometheus · Grafana<br/>Node Exporter"]
    end
    subgraph WIFI["WIFI"]
      RAD["FreeRADIUS<br/>WPA2-Enterprise · EAP-TTLS"]
    end
    subgraph DMZ["DMZ"]
      WEB["Web · Nginx"]
      MAIL["Postfix · Dovecot<br/>Roundcube (HTTPS)"]
      STR["Streaming<br/>RTMP/HLS · FFmpeg"]
    end
    MK1["MikroTik<br/>NAT/PAT · VLAN · IPsec"]
  end
  subgraph SUC["SUCURSAL"]
    direction TB
    MK2["MikroTik · IPsec"]
    DNS2["BIND9 esclavo"]
    EQ["Equipos · WiFi"]
  end
  RAD -- LDAPS --> LDAP
  MAIL -- login LDAP --> LDAP
  DNS1 -. transferencia de zona .-> DNS2
  MK1 <== "VPN IPsec site-to-site" ==> MK2
  MK2 --- EQ
```

- **Automatización:** script Bash que da de alta o baja dominios (VirtualHost, FTP, SSL) desde MySQL, con auditoría por triggers.
- **Monitorización:** Prometheus + Grafana con CPU, memoria, disco y red de cada máquina en tiempo real.
- **Seguridad:** escaneo con Nmap y prueba de ARP Poisoning capturada con Wireshark.

<!-- TODO: si subes la documentación o configs del proyecto a un repo, enlázalo aquí. Revisa antes que no haya contraseñas, claves ni IPs públicas. -->

### `> cat /var/log/experiencia`

| | |
|---|---|
| **2025–2026** | **Técnico HelpDesk N1-N2** · Jesuites Sant Ignasi — incidencias de hardware, software y conectividad; gestión con Jira y Microsoft Intune; despliegue de equipos; cableado estructurado y switches; soporte audiovisual. |
| **2023–2024** | **Administración de oficina** · Mapfre — gestión y análisis de datos en Microsoft Access; documentación y reporting. |

### `> ls /formación`

- **GS Desarrollo de Aplicaciones Web** · Jesuites Bellvitge · 2026–2027 *(en curso)*
- **GS Administración de Sistemas Informáticos en Red** · Jesuites Bellvitge · 2024–2026
- **GM Sistemas Microinformáticos y Redes** · Innovación Profesional · 2022–2024

**Idiomas:** castellano · catalán · inglés

---

<p align="center"><sub><code>exit 0</code></sub></p>
