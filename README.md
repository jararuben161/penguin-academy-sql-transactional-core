# penguin-academy-sql-transactional-core

Diseño e implementación de un núcleo transaccional en SQL a partir de archivos CSV.

## Introducción

Este proyecto parte de un problema real en el trabajo con datos: la información de un negocio llega en archivos CSV sueltos, sin relaciones ni controles. Un CSV no avisa si un cliente aparece duplicado, si un pedido apunta a un cliente que no existe o si un monto viene mal escrito.

La idea fue construir una base de datos relacional en PostgreSQL que reciba esos archivos y los convierta en un sistema ordenado y confiable. El dominio es una tienda en línea con siete archivos: clientes, productos, pedidos, ítems de pedido, pagos, historial de estados y auditoría de cambios.

El objetivo no fue solo guardar los datos, sino que la propia base impida que entren datos inválidos y permita detectar inconsistencias con consultas de auditoría.

## Desarrollo

### Herramientas principales

| Herramienta | Para qué se usó |
|---|---|
| PostgreSQL | Motor de base de datos donde vive todo el proyecto |
| pgAdmin | Administración de la base, ejecución de scripts y revisión de tablas |
| SQL | Creación de tablas, carga, migración y consultas |
| COPY / Import | Carga masiva de los CSV a la base |

### Etapas del proyecto

**1. Configuración del entorno.** Instalación de PostgreSQL y pgAdmin, verificación de la conexión y creación de la base `penguin_challenge`.

**2. Modelado relacional.** Análisis de los siete CSV para identificar entidades, campos y relaciones. De ahí salió un esquema con:
- claves primarias (`PRIMARY KEY`) en cada tabla;
- claves foráneas (`FOREIGN KEY`) que conectan, por ejemplo, pedidos con clientes y pagos con pedidos;
- restricciones `NOT NULL`, `UNIQUE` (por ejemplo, el correo de cada cliente) y `CHECK`;
- tipos de datos adecuados, como `NUMERIC(12,2)` para dinero y `TIMESTAMP` para fechas.

**3. Tablas de staging.** Los CSV primero se cargan en tablas de paso, sin restricciones, como una zona de aterrizaje. Así los datos crudos entran sin errores y recién después se validan.

**4. Migración con validación.** Los datos pasan de staging a las tablas finales convirtiendo los tipos. En este paso la base rechaza cualquier fila que rompa una regla.

**5. Verificación de integridad.** Se comparan los conteos de filas entre origen y destino, y se prueban las restricciones para confirmar que funcionan.

**6. Consultas de auditoría y seguridad.** Consultas para detectar inconsistencias en los datos y un análisis de seguridad frente a inyección SQL (SQL Injection).

### Estructura del repositorio

```
Procesos/   Scripts numerados en el orden de ejecución, y el archivo Proceso con el plan
SQL/        Staging, esquema e inserción
consultas/  Consultas de auditoría
data/       Archivos CSV de origen
```

## Conclusión

El proyecto muestra cómo se combinan las herramientas para pasar de datos desordenados a datos confiables:

- **Los CSV** son el origen: rápidos de entregar, pero sin ninguna garantía.
- **El staging** funciona como una sala de espera: recibe todo sin quejarse, para poder revisarlo con calma.
- **Las restricciones** (claves, `UNIQUE`, `CHECK`, `NOT NULL`) son el control de entrada: solo pasa lo que cumple las reglas.
- **Las consultas de auditoría** son la revisión final: confirman que lo que quedó guardado tiene sentido.

