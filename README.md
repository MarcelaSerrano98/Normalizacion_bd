# 📊 Club Deportivo - Gestión de Entrenamientos y Eventos

**Autor:** Laura Albarracín  
**Fecha de entrega:** [Completa con la fecha de entrega si aplica]  
**Versión:** 1.0  
**Base de datos:** `club_deportivo`  
**Gestor:** MySQL 8+

---

## 📘 Descripción General

Este proyecto implementa una base de datos relacional para la gestión integral de un club deportivo amateur. Está diseñada para registrar información sobre entrenamientos, sesiones, jugadores, eventos deportivos, patrocinadores, recursos y personal involucrado.

Permite llevar un control estructurado sobre:
- Sedes deportivas y canchas.
- Programas de entrenamiento y sesiones.
- Jugadores y sus métricas de rendimiento.
- Eventos deportivos y equipos participantes.
- Personal técnico, voluntarios y árbitros.
- Recursos logísticos y patrocinadores.

---

## 🧱 Modelo de Datos

La base de datos está normalizada hasta **tercera forma normal (3FN)**. Se usaron claves foráneas, restricciones `UNIQUE` y relaciones N:M a través de tablas intermedias.

### 🗂️ Tablas principales:
- `sede`, `cancha`, `categoria`, `jugador`, `programa_entrenamiento`
- `sesion`, `jugador_programa`, `asistencia_sesion`, `metrica_jugador`
- `evento`, `equipo`, `evento_equipo`, `persona`, `evento_personal`
- `patrocinador`, `evento_patrocinador`, `recurso`, `evento_recurso`
- `incidencia`

---

## 📥 Scripts Incluidos

1. `01_create_database.sql` → Crea la base de datos y todas las tablas.
2. `02_insert_data.sql` → Inserta datos de prueba en orden lógico.
3. `03_permisos.sql` → Crea roles y asigna privilegios por usuario.
4. `04_procedimientos_funciones.sql` → Procedimientos y funciones útiles para reportes.
5. `ER_diagram.png` → Imagen del modelo relacional exportado desde StarUML.

---

## 👥 Usuarios del sistema

| Usuario       | Rol           | Permisos clave                                                       |
|---------------|----------------|------------------------------------------------------------------------|
| `admin`       | Administrador  | Todos los privilegios (GRANT, SELECT, INSERT, UPDATE, DELETE, etc.) |
| `cajero`      | Operador       | Lectura y escritura limitada sobre pedidos, facturas, productos.     |
| `analista`    | Estadístico    | SELECT + ejecución de funciones y procedimientos.                    |
| `desarrollador` | Técnico BD     | ALTER, DROP, INDEX, TEMPORARY TABLES, sin límite de consultas.       |

---

## 🔐 Seguridad y rendimiento

- Se establecen **límites de consultas por hora** para evitar abuso de recursos (excepto para desarrollador).
- Se utiliza **control de acceso granular** (GRANT) sobre objetos específicos.
- Se contempla el uso de procedimientos y funciones almacenadas para encapsular lógica de negocio.

---

## 🧪 Recomendaciones de prueba

- Ejecuta los scripts **en orden** para garantizar integridad referencial.
- Verifica los formatos de fecha en `YYYY-MM-DD` o `YYYY-MM-DD HH:MM:SS`.
- Usa clientes como **MySQL Workbench** o **DBeaver** para ejecutar los scripts con encoding UTF-8.

---

## 📌 Diagrama Entidad-Relación (ERD)

El modelo fue diseñado en **StarUML** usando notación UML estándar y está disponible como:
- Imagen `.png`
- Archivo `.mdj` (proyecto StarUML editable)

---

## ✅ Estado del proyecto

✔️ Estructura validada  
✔️ Inserts funcionales y ordenados  
✔️ Relacionado correctamente  
✔️ Pruebas realizadas con claves foráneas  
✔️ Incluye procedimientos, funciones y usuarios con permisos  

---

## 📬 Contacto

Para cualquier duda o retroalimentación sobre este proyecto, puedes contactar a **Laura Albarracín**.

