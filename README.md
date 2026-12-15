# Gestor de Comisiones CACR — v0.1
Prototipo estático. Abrir index.html o publicar los archivos en la raíz de GitHub Pages. Solo datos ficticios. No hay autenticación ni seguridad de acceso; localStorage conserva datos en el navegador, no sincroniza. Montserrat se solicita a Google Fonts (Arial de respaldo); validar política institucional. Logo recortado de la página 9 del manual, sustituir por archivo maestro aprobado antes de producción.
## Próximos requerimientos
- Identidad Entra ID con invitados y permisos por comisión, autorización efectiva en API/datos; validar con TI.
- Microsoft Lists: comisiones, miembros, asignaciones, planes, proyectos, indicadores, sesiones, asistencia, acuerdos, compromisos, avances y eventos de auditoría. IDs y relaciones; historial y control de cambios.
- SharePoint: expedientes, evidencias y actas firmadas; Power Automate: convocatorias, alertas, aprobaciones e informes; Power BI: gestión consolidada.
- Validar reglamento, formatos, quórum, votaciones, aprobación de planes, periodos, firmas, roles y licencias antes de producción.
- Analítica: adopción, actas, informes y actividad; no recopilar datos personales innecesarios. Actualmente solo se registran eventos locales de guardado.
## Prueba
Crear proyecto con meta 10, programar sesión, crear acta asociada con avance 5 y compromiso con plazo; comprobar indicador 50%, cambiar estado del compromiso, recargar y verificar persistencia. Cambiar comisión y comprobar separación de datos de prueba. No es una prueba de seguridad.

## v0.2
Identidad actualizada y ejercicio ficticio precargado en Innovación si no hay registros existentes. Se conserva la clave de almacenamiento anterior. Datos locales, sin autenticación.
