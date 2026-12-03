# Guía de despliegue (resumen)

Orden recomendado. Cambia siempre las contraseñas de los ejemplos por las tuyas y no las subas al repositorio.

## 1. servidor1: base de datos y DNS
1. Instalar MySQL y dejar `bind-address` en `127.0.0.1,<IP de servidor1>`.
2. Firewall: permitir el puerto 3306 **solo** desde la IP de servidor2.
3. Crear cada base y su usuario ligado a la IP de servidor2 (`'usuario'@'IP_servidor2'`).
4. Registrar el nombre del sitio en la zona DNS, subir el *serial* y reiniciar bind9:
   `named-checkzone <zona> <archivo>` y `systemctl restart bind9`.

## 2. servidor2: aplicación
1. Instalar Node 22 (NodeSource), `git` y el cliente `mysql`.
2. Crear el usuario de sistema: `adduser --system --group --no-create-home nodeapps`.
3. Clonar el repositorio en `/srv/<proyecto>/app`.
4. Cargar los esquemas desde servidor2: `mysql -h <IP_servidor1> -u <usuario> -p <base> < db/schema.sql`.
5. Por cada microservicio: `npm ci --omit=dev`, `cp .env.example .env`, editar `.env`,
   `chmod 640 .env && chgrp nodeapps .env`.
6. Copiar el `.service` a `/etc/systemd/system/`, luego `systemctl daemon-reload` y `systemctl enable --now <servicio>`.
7. Gateway: `a2enmod proxy proxy_http`, copiar el host virtual a `sites-available`, `a2ensite`, `apache2ctl configtest`
   y **`systemctl restart apache2`** (los módulos nuevos no se cargan con `reload`).
8. Firewall: permitir solo los puertos 22 y 80.

## 3. Verificación
- `systemctl is-active ms-usuarios ms-productos ms-clientes ms-pedidos apache2`
- `curl http://127.0.0.1:<puerto>/health` por cada servicio.
- Desde Windows: login por el gateway y la colección de Postman.
- Logs: `journalctl -u <servicio> -f` y `/var/log/apache2/<sitio>_access.log`.
- Con un servicio detenido: lecturas con aviso (200) y escrituras con 503.

## 4. Orden de encendido
Primero servidor1 (MySQL y DNS) y después servidor2.

## Problemas que encontré y cómo se resolvieron
| Síntoma | Causa | Solución |
|---|---|---|
| 403 en `/api` tras activar los módulos de proxy | `reload` no carga módulos nuevos | `systemctl restart apache2` |
| `Access denied` en MySQL | La contraseña no coincidía con la del usuario creado | `ALTER USER ... IDENTIFIED BY ...` |
| 401 «Token inválido o vencido» | Token de otra `JWT_SECRET` o vencido | Volver a hacer login y guardar el token |
