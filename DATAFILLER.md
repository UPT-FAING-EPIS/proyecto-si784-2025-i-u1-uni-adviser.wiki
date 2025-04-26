# Sistema DataFiller

## Descripción
**DataFiller** es un sistema web desarrollado en PHP bajo el patrón **MVC**, que permite registrar usuarios y administrar sus planes de uso de datos. Se utiliza **Visual Studio Code** como entorno de desarrollo y **XAMPP** como servidor local.

---

## Estructura del Proyecto

- `config/` → Configuración de la base de datos.
- `controllers/` → Lógica de negocio (Login, Registro, etc.).
- `models/` → Modelos de datos (por ejemplo, `Usuario.php`).
- `views/` → Vistas de usuario (páginas `PHP/HTML`).
- `css/` → Archivos de estilos (`styles.css`).
- `images/` → Imágenes del sistema.
- `script/` → Scripts JavaScript.
- `videos/` → Recursos de video.
- `index.php` → Página de inicio pública.

---

## Diagramas

- **Modelo MVC**: Organiza el código en Modelos, Vistas y Controladores.
- **Base de datos**: Tablas `TBUSUARIO`, `TBPLAN`.
- **Diagrama de Componentes**: Separación en paquetes lógicos (`Config`, `Controllers`, `Models`, `Views`, `Assets`).

---

## Instalación

1. Clona el repositorio.
2. Coloca el proyecto en la carpeta `htdocs` de XAMPP.
3. Crea la base de datos usando el script proporcionado.
4. Configura el acceso en `config/database.php`.
5. Inicia Apache y MySQL en XAMPP.
6. Accede en tu navegador a `http://localhost/datafiller/index.php`.

---

## Herramientas utilizadas
- PHP 8.x
- MySQL
- XAMPP
- Visual Studio Code
- GitHub

---

## Autores
**Sebastián Nicolas Fuentes Avalos**
**Gabriela Luzkalid Gutierrez Mamani**
**Mayra Fernanda Chire Ramos**
Contacto: 
[sf2022073902@virtual.upt.pe]
[gg2022074263@virtual.upt.pe]
[mc2021072620@virtual.upt.pe]