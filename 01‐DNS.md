## 01 Arquitectura y requisitos

BIND resuelve los nombres del dominio `guazha.lab`.

| Servidor | IP | Puerto | Paquetes |
|---|---|---|---|
| srv-guazha | 192.168.3.28 | 53 TCP/UDP | bind, bind-utils |

Configuración: `/etc/named.conf` y `/var/named/guazha.lab.zone`.
Respaldo: `/root/backups_interciclo/named.conf.original`.

## 02 Despliegue y configuración
Se verificó el respaldo named.conf.original en /root/backups_interciclo/.

<img width="850" height="182" alt="Captura de pantalla 2026-11-21 180713 (1)" src="https://github.com/user-attachments/assets/f87523cd-1d9b-4429-b122-52c822e23242" />


Se permitió consultar desde la red local y se declaró la zona `guazha.lab`.

<img width="1142" height="712" alt="Captura de pantalla 2026-11-21 123355" src="https://github.com/user-attachments/assets/28ba1672-0b82-4b03-be89-33c0d8df1a6f" />

Se crearon registros NS y A para los servicios. La zona se validó con resultado OK.
<img width="1138" height="705" alt="Captura de pantalla 2026-11-21 125711" src="https://github.com/user-attachments/assets/b7b926dd-dbfd-4083-919d-5c4bf16a2228" />



## 03 Aseguramiento: SELinux y firewall

Se aplicaron permisos de lectura para named y el contexto SELinux `named_zone_t`.

<img width="777" height="136" alt="Captura de pantalla 2026-11-22 101740" src="https://github.com/user-attachments/assets/3972fd8a-3ee5-48d6-a439-be0880b079be" />

Se permitió el servicio DNS en firewalld, manteniendo las protecciones activas.

<img width="1146" height="550" alt="Captura de pantalla 2026-11-21 180433 (2)" src="https://github.com/user-attachments/assets/0f634b07-4350-4cb8-817e-58b63851beb6" />

## 04 Pruebas de aceptación y troubleshooting

Se comprobó el servicio named activo y habilitado.

<img width="772" height="107" alt="image" src="https://github.com/user-attachments/assets/ffad0e2d-3566-44d5-8328-dc82ca48da43" />

Desde Windows se resolvió `web.guazha.lab` como `192.168.3.28`.

<img width="486" height="582" alt="Captura de pantalla 2026-11-21 154549" src="https://github.com/user-attachments/assets/a254c339-6419-4bf1-abf4-121c5291dca5" />


**Incidente resuelto:** inicialmente se copió `/etc/hostname` como respaldo DNS. Se corrigió el origen a `/etc/named.conf` y se verificó que ambos archivos coincidieran con cmp.