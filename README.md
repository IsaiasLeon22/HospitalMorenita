# Sistema de Gestión Hospitalaria (HospitalMorenita)

Aplicación web integral desarrollada en **PHP** y **MySQL** para la administración de servicios médicos, gestión de compras, agenda/contacto y comunicación en línea.

## Características principales
- **Arquitectura estructurada:** Separación de lógica de negocio y flujo mediante carpetas de `Clases` y `Controladores`.
- **Módulos funcionales:** Gestión de médicos (`medicos.php`), catálogo de servicios (`servicios.php`), módulo de compras (`compras.php`), chat (`chat.php`) y contacto (`contacto.php`).
- **Base de datos relacional:** Modelado y script de creación e inicialización incluido (`script.sql`).

## Tecnologías utilizadas
- **Backend:** PHP
- **Base de Datos:** MySQL / SQL (`script.sql`)
- **Frontend:** HTML5, CSS3, JavaScript

## Instalación y despliegue local
1. Clona el repositorio dentro de la carpeta pública de tu servidor local (ej. `htdocs` en XAMPP o `www` en WAMP):
   ```bash
   git clone [https://github.com/IsaiasLeon22/HospitalMorenita.git](https://github.com/IsaiasLeon22/HospitalMorenita.git)
Importa el archivo script.sql en tu gestor de base de datos (phpMyAdmin o MySQL Workbench).

Verifica los parámetros de conexión a la base de datos en la carpeta Clases / Controladores.

Inicia Apache y MySQL, y abre http://localhost/HospitalMorenita en tu navegador.
