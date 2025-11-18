# 3.1 Interfaces de usuario
MiParqueo utiliza interfaces sencillas y responsivas, garantizando usabilidad, accesibilidad y mensajes claros para todos los usuarios: estudiantes, docentes, vigilantes y administradores.

1. **Pantalla de Inicio de Sesión (Login)**

![image](https://github.com/user-attachments/assets/cbe0543c-d28b-4878-8ab5-5dc04d66a40d)

**Descripcion:** Formulario con fondo azul, logo en la parte superior, campos para correo institucional y contraseña, botones “Cancelar” e “Iniciar sesión”

2. **Panel Principal del Usuario: consultar disponibilidad y gestionar reservas**

![image](https://github.com/user-attachments/assets/b25d41ab-9a3f-44bb-98f9-92ad1757cd12)

**Descripcion**: Panel con vista de espacios coloreados: Verde = disponible, Amarillo = reservado, Rojo = ocupado, Gris = bloqueado, Botón principal: “Crear Reserva”.

3. **Formulario para Crear una Reserva**

![image](https://github.com/user-attachments/assets/99b2c370-7bc3-44db-9d8d-e51194cf71e1)

**Descripcion:** Formulario con selectores de fecha y hora, campo de placa, y selección de espacio disponible.

4. **Panel Administrativo: gestionar usuarios, espacios y reportes**

![image](https://github.com/user-attachments/assets/fde688cf-b061-40b3-a527-f603577d2431)

**Descripcion:** Barra de navegación superior, tarjetas con estadísticas, tabla de espacios con acciones administrativas como bloquear, liberar, editar o forzar liberación.

5. **Panel del Vigilante: validar accesos y registrar entradas/salidas**

![image](https://github.com/user-attachments/assets/dc6b6c4a-0325-4662-b314-124eb91cd229)

**Descripcion:** Interfaz para validación de reservas en tiempo real, con botones claros para registrar entrada/salida, campos de búsqueda y mensajes de éxito o alerta.

6. **Pantalla de Historial y Gestión de Reservas**

![image](https://github.com/user-attachments/assets/0b59c89d-9aaf-40dd-a07b-28745cac7702)

**Descripcion:** Tabla con reservas ordenadas por fecha, estado visual y acciones disponibles (cancelar si está dentro del tiempo permitido).

# 3.2 Interfaces de hardware
No aplica.

MiParqueo es una aplicación web que no requiere hardware especializado.
Todos los usuarios interactúan con el sistema mediante computadores, tabletas o dispositivos móviles con navegador web moderno, acceso a internet y lector de correo institucional para validación de notificaciones.

# 3.3 Interfaces de software
A continuación se relacionan los productos de software externos con los que MiParqueo se conecta.
Sistema / Software | Función
-- | --
Servicio de correo institucional | Enviar recordatorios y alertas de reserva.
Servidor de base de datos (MySQL/PostgreSQL) | Almacenar información de usuarios, reservas y espacios.
Servidor web | Hospedaje del sistema.
Sistema de autenticación interno | Gestión de acceso y cifrado de contraseñas (bcrypt).
Navegadores compatibles | Chrome, Firefox, Edge, Safari.

# 3.4 Interfaces de comunicacion
MiParqueo se conecta con servicios externos utilizando los siguientes protocolos y canales:

Sistema Externo | Canal | Descripción de la Conexión | Puerto/Configuración | Seguridad/Restricciones
-- | -- | -- | -- | --
Servicio de Correo Institucional | SMTP | Envío de correos para notificaciones de reserva, recordatorios 30 minutos antes e indicación de expiración | Puerto 587 (STARTTLS) / 465 (SSL) | Autenticación institucional, cifrado TLS, reintentos automáticos
Base de Datos | Conexión SQL | El sistema se conecta para operaciones CRUD de usuarios, reservas y espacios | Puerto 3306 (MySQL) / 5432 (PostgreSQL) | Credenciales en servidor seguro, cifrado, integridad referencial, backups periódicos
Navegadores Web (Clientes) | HTTPS | Los usuarios acceden al sistema a través de navegador web seguro | Puerto 443 con certificado SSL/TLS | Autenticación por sesión, cierre automático por inactividad (10 minutos), validación de rol
Servidor Web | HTTP/HTTPS interno | Comunicación entre componentes del sistema (backend, tareas programadas) | Puertos internos según servidor | Acceso restringido, tokens internos, firewall institucional
