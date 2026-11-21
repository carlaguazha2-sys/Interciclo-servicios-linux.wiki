## 01 Arquitectura y requisitos

Servidor CentOS Stream 10 en VirtualBox y cliente Windows.

| Servidor | IP | Servicios |
|---|---|---|
| srv-guazha | 192.168.3.28/24 | DNS, Apache y SSH |

Puertos: 53 TCP/UDP, 80 TCP y 44 TCP.

## 02 Despliegue y configuración

Se respaldó `/etc/hostname` y se asignó el nombre `srv-guazha`.

<img width="782" height="552" alt="Captura de pantalla 2026-11-21 105912" src="https://github.com/user-attachments/assets/53cc21cb-5856-48a1-b40e-848a23470946" />


Se guardaron las copias de configuración en `/root/backups_interciclo/`.
<img width="850" height="182" alt="Captura de pantalla 2026-11-21 180713" src="https://github.com/user-attachments/assets/1d52f784-fd74-463c-8f0d-80e6bea614f3" />



## 03 Aseguramiento: SELinux y firewall

SELinux permanece en Enforcing. El firewall permite DNS, HTTP y SSH por el puerto 44.

<img width="1146" height="550" alt="Captura de pantalla 2026-11-21 180433" src="https://github.com/user-attachments/assets/7cbdba12-bbd1-40c1-936d-5a30f348671b" />


## 04 Pruebas de aceptación y troubleshooting

Se verificó la IP y la conexión a Internet: 10 paquetes enviados, 10 recibidos y 0 % de pérdida.


<img width="992" height="488" alt="Captura de pantalla 2026-11-21 185004" src="https://github.com/user-attachments/assets/79009f4c-c8e8-41f7-8f23-3fcdb9d61354" />

**Incidente resuelto:** se corrigió la ruta `/etc/hostaname` por `/etc/hostname` para realizar el respaldo.