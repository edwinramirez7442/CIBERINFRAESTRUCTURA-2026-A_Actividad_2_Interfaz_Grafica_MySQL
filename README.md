# Interfaz Gráfica con Conexión a MySQL 

Este proyecto consiste en una aplicación de escritorio desarrollada en **C#** con **WinForms** que permite establecer una conexión dinámica a una base de datos **MySQL**. La aplicación solicita credenciales al usuario y, tras una conexión exitosa, despliega la información de una tabla específica en un control DataGridView.

---

## Metodología de Desarrollo

### 1. Configuración del Proyecto
* **Entorno:** Visual Studio.
* **Tipo de Proyecto:** Aplicación desktop de Windows Forms (.NET Framework).
* **Librerías:** Se integró la librería `MySql.Data` para permitir la comunicación con el servidor de base de datos.

### 2. Diseño de la Interfaz (UI)
El formulario principal incluye los siguientes controles:
* **Labels y TextBoxes (5 de cada uno):** Para ingresar los parámetros de conexión:
    * Host (Servidor)
    * Base de Datos
    * Puerto
    * Usuario
    * Contraseña
* **Button:** Nombrado "Conectar", encargado de disparar el evento de conexión.
* **DataGridView:** Control destinado a mostrar los registros de la tabla `catPersonal`.
<img width="879" height="454" alt="Captura de pantalla 2026-03-16 200622" src="https://github.com/user-attachments/assets/da4c9cf3-aa84-4fa9-9879-e2ec983b958b" />


### 3. Implementación de la Lógica
Se codificó el evento del botón para realizar las siguientes acciones:
1. **Recolección de datos:** Captura las cadenas de texto de los TextBoxes.
2. **Cadena de Conexión:** Configura los parámetros necesarios para `MySqlConnection`.
3. **Consulta SQL:** Ejecuta un comando para seleccionar los datos de la tabla.
4. **Manejo de Errores:** Implementación de bloques para capturar excepciones en caso de datos incorrectos o fallos de red.

Código de Conexión

<img width="1564" height="720" alt="Captura de pantalla 2026-03-16 193912" src="https://github.com/user-attachments/assets/5516f3d3-84c5-4568-90a3-6c837e788f78" />

---

## Verificación y Pruebas

El sistema fue sometido a pruebas de validación con los siguientes resultados:

* **Conexión Fallida:** Si los datos son erróneos (como un Host inexistente), el sistema lanza un mensaje de error detallado.
  
<img width="880" height="640" alt="Captura de pantalla 2026-03-16 200704" src="https://github.com/user-attachments/assets/55132851-0f9d-4bba-974b-5642408b8982" />

* **Conexión Exitosa:** Al ingresar los datos correctos del servidor, el `DataGridView` se puebla automáticamente con la información de la base de datos.
  
<img width="880" height="454" alt="Captura de pantalla 2026-03-16 201019" src="https://github.com/user-attachments/assets/80dc57c2-58c1-4494-be6b-34350b607dba" />

---

## Conclusión
A través de esta actividad, se comprendió la importancia de la librería `MySql.Data` y la facilidad de vincular interfaces gráficas con gestores de bases de datos mediante eventos, siempre que los parámetros de conexión estén correctamente configurados.

---
**Desarrollado por:** Edwin Ivan Ramirez Gomez  
**Institución:** Universidad de Guadalajara - CUCEI  
