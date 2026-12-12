# Reporte de incidencias con UiPath

Robot de UiPath Studio que lee las incidencias desde PostgreSQL mediante ODBC y genera un reporte en CSV, listo para abrir en Excel.

## Flujo
1. Conecta a la base de datos
2. Ejecuta una consulta SQL
3. Escribe el resultado en un archivo CSV

## Requisitos
- UiPath Studio
- Driver psqlODBC y un DSN llamado `incidencias`
- Base de datos del proyecto Gestion-Incidencias
