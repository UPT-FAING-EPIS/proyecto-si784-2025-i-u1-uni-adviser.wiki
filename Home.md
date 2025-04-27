# Sistema DataFiller

## Descripción
**DataFiller** es un sistema web desarrollado en PHP bajo el patrón **MVC**, que permite generar datos de prueba realistas y consistentes para bases de datos, permitiendo a desarrolladores y equipos de aseguramiento de calidad (QA) realizar pruebas más precisas y eficientes. Al automatizar la creación de datos sintéticos que respeten la estructura y las restricciones de las bases de datos, DataFiller contribuye a mejorar la calidad del software y reducir el tiempo de desarrollo, sin comprometer la seguridad ni la privacidad. Se utiliza **Visual Studio Code** como entorno de desarrollo y un servidor de **ELASTIKA** para tener el sistema en la nube.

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

# 🚀 Roadmap de Versiones

## ✅ Versión 1.0.0 — (Lanzamiento Inicial - Abril 2025)
- Registro de nuevos usuarios.
- Solicitud de soporte técnico.
- Cancelación de suscripción premium.
- Recuperación de contraseña.
- Configuración de perfil de usuario.
- Acceso a documentación del sistema.
- Control de límite de consultas diarias.
- Inicio de sesión de usuarios.
- Carga de scripts SQL.

---

## 🛠️ Versión 2.0.0 — (En Progreso - Mayo 2025)
- Configuración de cantidad de registros a generar.
- Visualización previa de datos generados.
- Manejo de relaciones entre tablas.
- Generación de datos con valores nulos.
- Análisis automático de estructuras de tablas.
- Generación de datos masivos (plan premium).
- Suscripción al plan premium.
- Generación de datos básicos.
- Exportación de datos en formato SQL.

---

## 🧠 Versión 3.0.0 — (En Planificación - Junio 2025)
- Gestión de restricciones de integridad.
- Carga de esquemas NoSQL.
- Generación de datos personalizados por industria.
- Historial de generaciones previas.
- Detección de tipos de datos especiales.
- Notificaciones de sistema y actualizaciones.
- Exportación de datos en formato JSON.

---

## Autor
Contacto: [sf2022073902@virtual.upt.pe]
**SEBASTIÁN NICOLAS FUENTES AVALOS**    
Contacto: [gg2022074263@virtual.upt.pe]
**GABRIELA LUZKALID GUTIERREZ MAMANI**  
Contacto: [mc2021072620@virtual.upt.pe]
**MAYRA FERNANDA CHIRE RAMOS**