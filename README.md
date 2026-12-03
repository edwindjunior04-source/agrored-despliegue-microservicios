# AgroRed S.A. · Despliegue de microservicios en Linux

Proyecto del curso **Redes y Servicios Multimedia** (Universidad Autónoma de Occidente, 2026).
Sistema de 5 microservicios desplegado sobre una arquitectura de tres niveles, con gateway, DNS, firewall y autenticación JWT.

> Proyecto grupal. El código completo de todos los microservicios está en el repositorio del grupo:
> https://github.com/Danxsh02/agrored-diurno-g2
> Este repositorio reúne **mi parte**: el microservicio `ms-pedidos`, la documentación de despliegue y las pruebas.

## Arquitectura

```
 Windows (navegador)          servidor2 (172.16.1.59)                   servidor1 (172.16.1.58)
 ┌──────────────┐  :80   ┌──────────────────────────────┐  :3306   ┌──────────────────────┐
 │  Frontend    │ ─────► │ Apache (gateway / proxy      │ ───────► │ MySQL (una BD por    │
 │  (HTML/JS)   │        │ inverso)  → 127.0.0.1:300X   │          │ microservicio)       │
 └──────────────┘        │ ms-usuarios  :3001           │          │ DNS (bind9)          │
        ▲ DNS            │ ms-productos :3002           │          └──────────────────────┘
        └────────────────│ ms-clientes  :3003           │
        app.agrored.com  │ ms-pedidos   :3004  ◄── mío  │
                         │ ms-lotes     :3005           │
                         └──────────────────────────────┘
```

- **Microservicios** (Node.js + Express), cada uno en capas: rutas → controlador → servicio → repositorio.
- **Una base de datos por servicio** en MySQL; sin llaves foráneas entre servicios.
- **API REST** con **JWT** (HS256) con clave compartida; roles con respuestas 401 y 403.
- **Gateway** con Apache como proxy inverso; los servicios solo escuchan en `127.0.0.1`.
- **Degradación controlada:** si otro servicio no responde, las lecturas devuelven `null` con un aviso y las escrituras devuelven 503.
- **Seguridad:** firewall UFW (servidor2 solo 22 y 80; MySQL solo desde servidor2), usuarios de base de datos por IP, `.env` con permisos 640.

## Mi aporte

- Microservicio **`ms-pedidos`** (puerto 3004, base `pedidos_db`): CRUD, composición con clientes y productos mediante `?ids=`, timeout de 3 s.
- Despliegue de la aplicación en Linux: Node 22, usuario de sistema, unidades **systemd**, `.env`, host virtual y gateway en **Apache**, DNS en **bind9**.
- Pruebas con **Postman** a través del gateway: 22 de 23 casos con todos los servicios arriba, y la prueba con un servicio detenido (200 con aviso en lecturas, 503 en escrituras).
- Documentación de despliegue y de verificación.

## Contenido

| Carpeta o archivo | Qué hay |
|---|---|
| `src/`, `db/`, `package.json` | Código del microservicio `ms-pedidos` y su esquema SQL |
| `ms-pedidos/` | README detallado del microservicio y `.env.example` |
| `postman/` | Colecciones: una contra el gateway y otra contra `localhost` |
| `docs/` | Guía de despliegue y notas de operación |

## Tecnologías

Node.js, Express, MySQL, Apache, systemd, bind9 (DNS), UFW, JWT, REST, Postman, Git/GitHub, Linux (Ubuntu), Vagrant/VirtualBox.

## Autor

Edwin David Correa Cifuentes · Ingeniería Multimedia, UAO
