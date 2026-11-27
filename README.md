# MediCitas Web – Actividad 4
Proyecto académico derivado de la Actividad 2. Autores: Luis Ángel Rivera Pérez y Jair Sinisterra Carabalí.

## Alcance de esta versión
Prototipo funcional de gestión administrativa de citas con React, React Router, Axios, Express, SQLite y Swagger/OpenAPI. Usa datos de demostración; no procesa historias clínicas ni diagnósticos. No usar datos personales reales.

## Requisitos
Node.js 20 o superior y npm.

## Backend
```bash
cd backend
npm install
npm run dev
```
API: http://localhost:4000/api/citas  
Swagger UI: http://localhost:4000/api-docs  
La base SQLite `medicitas.db` se crea automáticamente.

## Frontend
En otra terminal:
```bash
cd frontend
npm install
npm run dev
```
Abrir la URL indicada por Vite (normalmente http://localhost:5173).

## Pruebas manuales sugeridas
1. Consultar la lista inicial de citas.
2. Registrar una cita con paciente, profesional, especialidad, fecha y hora.
3. Intentar registrar otra cita con el mismo profesional, fecha y hora: la API debe rechazar el conflicto.
4. Cancelar una cita y verificar el estado.
5. Probar rutas Inicio, Citas y Nueva cita.

## Publicación
Frontend: servicio estático compatible con Vite (por ejemplo, Vercel o Netlify). Backend: servicio Node.js (por ejemplo, Render). Configurar `VITE_API_URL` con la URL pública del backend y `PORT` en el proveedor. Para producción se requiere autenticación real, autorización por roles, HTTPS, secretos en variables de entorno, copias de seguridad, validación adicional, monitoreo y revisión de privacidad.

## Seguridad y límites
La autenticación y los roles se describen en el diseño de la Actividad 2, pero esta versión académica no implementa autenticación real. La API de demostración no debe exponerse con datos reales. La base de datos contiene registros ficticios de ejemplo.
