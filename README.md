# Alejandría · Sistema de gestión de biblioteca

Aplicación de escritorio para administrar una biblioteca: socios y membresías, inventario de ejemplares, reportes y administración del sistema con seguridad por perfiles.

Trabajo de Diploma de **Ingeniería en Sistemas Informáticos** (Universidad Abierta Interamericana, UAI).  
Autor: **Iván Marcelino Paco** · [LinkedIn](https://www.linkedin.com/in/ivan-paco-626745298/)

---

## Funcionalidades

**Membresías (recepción)**
- Alta, modificación, baja y reactivación de socios.
- Renovación de membresías prepagas de 1 a 12 meses.
- Cobro en efectivo, por transferencia o con tarjeta de débito o crédito. El número se valida con el algoritmo de Luhn y solo se guardan la marca y los últimos 4 dígitos.

**Inventario**
- Registro de ejemplares, ubicación y estado de conservación.
- Auditorías de inventario por sección.
- Informe de patrimonio.

**Reportes**
- Recaudación y vencimientos de membresías.
- Reporte de socios exportable a PDF.

**Administración y seguridad**
- Gestión de usuarios, perfiles y permisos. Cada usuario ve solo el menú de su rol.
- Bitácora de eventos (exportable a PDF) y bitácora de cambios de socios.
- Dígitos verificadores horizontales y verticales (DVH/DVV) para detectar alteraciones en la base de datos, con pantalla de reparación.
- Backup y restore de la base de datos desde la aplicación.
- Bloqueo del usuario después de 3 intentos fallidos de login.
- Interfaz en 3 idiomas: español, inglés y japonés.

## Tecnologías

| Área | Tecnología |
|---|---|
| Lenguaje | C# |
| Plataforma | .NET Framework 4.7.2, Windows Forms |
| Base de datos | SQL Server, acceso con ADO.NET (`Microsoft.Data.SqlClient`) |
| Librerías | iTextSharp (PDF), Newtonsoft.Json (archivos de idioma), serialización XML |
| Modelado | UML en Enterprise Architect |
| Control de versiones | Git y GitHub |

## Arquitectura

El sistema está organizado en cinco capas:

| Capa | Responsabilidad |
|---|---|
| **GUI** | Formularios de Windows Forms (presentación) |
| **BLL** | Lógica de negocio y validaciones |
| **DAL** | Acceso a datos con ADO.NET |
| **BE** | Entidades de negocio |
| **Servicios** | Servicios transversales: seguridad, sesión, idiomas, bitácora, encriptación |

### Patrones de diseño aplicados
- **Composite:** estructura de permisos (familias y patentes) asignados a perfiles.
- **Observer:** cambio de idioma en tiempo real en todos los formularios abiertos.
- **Singleton:** manejo de la sesión del usuario.
- **Memento:** historial de cambios en la asignación de permisos.
- **Adapter:** exportación de la estructura de permisos.

### Seguridad
- Contraseñas almacenadas con hash **SHA-256**.
- Integridad de la base de datos controlada con **DVH/DVV**.

## Cómo ejecutarlo

**Requisitos:** Windows 10 u 11, Visual Studio 2022, .NET Framework 4.7.2 y SQL Server 2019 Express o superior con SQL Server Management Studio.

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/IvanPaco0/Trabajo-Diploma-IvanPaco.git
   ```
2. Crear la base **Alejandria_DB** restaurando su respaldo en SQL Server Management Studio (el archivo `Alejandria_DB.bak` está disponible a pedido).
3. Abrir `AlejandriaLibros.sln` en Visual Studio, restaurar los paquetes NuGet y ejecutar el proyecto **GUI**.
4. En el primer inicio, la aplicación detecta las instancias de SQL Server instaladas y pide elegir a cuál conectarse. La conexión usa autenticación de Windows.

### Usuarios de prueba

| Usuario | Contraseña | Rol |
|---|---|---|
| Maria12 | 1234 | Administrador |
| LauraR | Recepcion2026 | Recepcionista |
| DiegoI | Inventario2026 | Encargado de inventario |
| SofiaS | Supervisor2026 | Supervisor |
# AlejandriaLibros
