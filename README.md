# Bastion-Guacamole#

Centralisation et sécurisation des accès distants avec Apache Guacamole.

## Architecture

| VM | Rôle | Protocole |
|---|---|---|
| Bastion Guacamole | Tomcat + Nginx | - |
| Debian CLI | Serveur SSH | SSH |
| Debian GUI | Bureau distant | VNC (XFCE) |
| Windows 10 | Bureau distant | RDP |

## Job 02 - Installation Guacamole
- Installation Tomcat + Guacamole 1.5.5
- Connexions SSH, VNC et RDP configurées et testées

## Job 03 - Sécurisation HTTPS
- Reverse proxy Nginx avec certificat SSL auto-signé
- Tomcat restreint à 127.0.0.1:8080 (inaccessible depuis l'extérieur)

## Job 04 - Groupes et utilisateurs
| Groupe | Accès |
|---|---|
| Admin | Toutes les VM |
| Linux | Debian CLI + Debian GUI |
| UI | Windows + Debian GUI |
| Windaube | Windows uniquement |

## Job 05 - Double interface réseau
- ens33 (192.168.22.x) : accès portail Guacamole
- ens36 (192.168.100.1) : réseau privé vers les VMs
