# 📋 Requisitos del Sistema

## ⚙️ Requisitos Funcionales (RF)
Alineados directamente con las 12 pantallas obligatorias del proyecto:

* **RF01 - Gestión de Usuarios y Autenticación**: Registro con validación en tiempo real, *Progressive Disclosure*, indicador de fortaleza de contraseña, inicio de sesión, recuperación de clave, acceso como invitado y edición de perfil/métodos de pago.
* **RF02 - Catálogo y Exploración**: *Landing Page* con propuesta de valor y CTA; catálogo en cuadrícula (*grid*) con filtros por categoría (corte, color, tratamientos) mostrando precio, duración e imagen.
* **RF03 - Detalle de Servicios y Especialistas**: Descripción completa, galería de resultados previos (portafolio) y lista de estilistas especializados.
* **RF04 - Agendamiento de Citas (Core)**: Calendario interactivo en tiempo real, selección explícita de estilista (con reseñas/fotos) u opción *"Sin preferencia"*, y pantalla de resumen con costo total.
* **RF05 - Gestión de Citas (Cliente)**: Dashboard con citas próximas, historial, favoritos y opciones para reagendar o cancelar con notificaciones automáticas.
* **RF06 - Dashboard Administrativo (Staff)**: Agenda diaria y semanal para administrar reservas, supervisar estados (confirmada, completada, cancelada) y consultar estadísticas básicas.

## 🛡️ Requisitos No Funcionales (RNF)
Basados en estándares **ISO/IEC 25010** y **FURPS**:

* **RNF01 - Usabilidad**: Cumplimiento estricto de las leyes de Fitts, Hick y Tesler.
* **RNF02 - Accesibilidad (WCAG 2.1 Nivel AA)**: Contraste mínimo de `4.5:1` en texto normal y `3:1` en texto grande; navegación completa por teclado y atributos `alt` descriptivos.
* **RNF03 - Desempeño**: Tiempos de carga y consulta de disponibilidad menores a **2 segundos**; soporte para concurrencia en horas pico.
* **RNF04 - Compatibilidad (Responsive)**: Enfoque *Mobile-First* adaptable desde `320px` hasta `1920px`, compatible con Chrome, Firefox, Safari y Edge.
* **RNF05 - Seguridad**: Encriptación de credenciales (ej. *Hashing* con Bcrypt) y cierre automático de sesión por inactividad.
