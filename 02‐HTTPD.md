## 01 Arquitectura y requisitos

Apache publica la página de prueba desde CentOS para acceder mediante el dominio.

| Servidor | Dominio | Puerto | Paquete |
|---|---|---|---|
| srv-guazha | web.guazha.lab | 80 TCP | httpd |

Configuración: `/etc/httpd/`.
Directorio web: `/var/www/html/`.
Respaldo: `/root/backups_interciclo/httpd.original/`.

## 02 Despliegue y configuración

Se instaló Apache y se habilitó su inicio automático.

<img width="1153" height="713" alt="Captura de pantalla 2026-11-21 143904" src="https://github.com/user-attachments/assets/c82d51c3-33ee-42c5-b012-162abcb128c9" />


Se respaldó la configuración y se definió `ServerName web.guazha.lab`.

<img width="952" height="398" alt="Captura de pantalla 2026-11-21 181315" src="https://github.com/user-attachments/assets/407e44e0-46b8-47b3-b2e6-dfeba62584fc" />


## 03 Aseguramiento: SELinux y firewall

Se comprobó SELinux en Enforcing, el contexto del directorio web y la autorización del puerto 80.
<img width="2172" height="724" alt="Terminal SELinux_ permisos y puertos HTTP" src="https://github.com/user-attachments/assets/f2477735-ab79-4702-99ea-1272cde394fb" />



Se permitió HTTP en firewalld.

<img width="1679" height="937" alt="Configuración del firewall en terminal" src="https://github.com/user-attachments/assets/2d7f67ee-e89d-46bb-ae2c-b6df71112da1" />


## 04 Pruebas de aceptación y troubleshooting

Desde Windows se abrió la página de prueba mediante `http://web.guazha.lab`.

<img width="2172" height="724" alt="Página de prueba del servidor HTTP" src="https://github.com/user-attachments/assets/f89f3189-6453-4143-b10a-8912725401fd" />


**Incidente resuelto:** Apache mostraba el aviso AH00558. Se configuró ServerName, se validó con `Syntax OK` y se recargó el servicio.