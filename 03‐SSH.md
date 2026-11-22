## 01 Arquitectura y requisitos

SSH permite administrar CentOS remotamente desde Windows.

| Servidor | Dominio | Puerto | Paquete |
|---|---|---|---|
| srv-guazha | admin.guazha.lab | 44 TCP | openssh-server |

Configuración: `/etc/ssh/sshd_config`.
Respaldo: `/root/backups_interciclo/sshd_config.original`.

## 02 Despliegue y configuración

Se verificaron el paquete instalado y el respaldo de la configuración SSH.

<img width="1155" height="115" alt="Captura de pantalla 2026-11-21 174437" src="https://github.com/user-attachments/assets/03a0e181-cd49-4840-ac5b-111438cd239b" />



Se comprobó la configuración del puerto personalizado 44.

<img width="2038" height="772" alt="Grep exitoso en sshd_config" src="https://github.com/user-attachments/assets/046f25f4-803b-4e81-b572-f03ab6fde7a8" />


## 03 Aseguramiento: SELinux y firewall

SELinux permanece en Enforcing y autoriza el puerto 44 mediante ssh_port_t.

<img width="2188" height="719" alt="Puertos SSH mostrados en terminal" src="https://github.com/user-attachments/assets/e101b8f6-bbc2-424e-ae15-2a8ccf3a9bd7" />


El firewall permite 44/TCP y se retiró la regla del puerto estándar 22.
<img width="1679" height="937" alt="Configuración del firewall en terminal (2)" src="https://github.com/user-attachments/assets/3fc3fd3e-fe8d-4b78-9448-45a47767ee19" />



## 04 Pruebas de aceptación y troubleshooting

Desde Windows se estableció la conexión mediante el dominio y el puerto 44.

<img width="916" height="297" alt="Captura de pantalla 2026-11-21 180613" src="https://github.com/user-attachments/assets/b851ab27-b9e1-48dc-9642-fe7dba2309e2" />



Se verificaron el usuario, el hostname y los datos de la conexión remota.

<img width="2179" height="722" alt="Terminal SSH con comandos y conexión" src="https://github.com/user-attachments/assets/23d7d979-51d4-4627-93a1-ecc72d088153" />


**Incidente resuelto:** el primer intento de autenticación fue rechazado. Se volvió a introducir correctamente la contraseña del usuario fheras y se estableció la conexión.