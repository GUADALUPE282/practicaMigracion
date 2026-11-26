<div align="center">
<table style="width:100; border:none;">
    <tr>
    <td align="left" style="border:none; width:20%;">
      <img src="imagenes/logotec.ong.png" width="160" alt="TecNM">
    </td>
    <td align="center" style="border:none; width:60%;">
    </td>
    <td align="right" style="border:none; width:20%;">
      <img src="imagenes/logoit.png" width="90" alt="ITMA II">
    </td>
  </tr>
</table>


# TECNOLOGICO NACIONAL DE MEXICO

## INSTITUTO TECNOLOGICO DE MILPA ALTA ll
<br>

### INGENIERÍA EN SISTEMAS COMPUTACIONALES

<br>
<br>

### ADMINISTRACION DE BASE DE DATOS
### DOCENTE. BOLLAS PAREDES DIEGO ALBERTO
<br>


### PRACTICA MIGRACION DE BASES DE DATOS EN MARIADB
<br>

### 5° SEMESTRE
<br>

### JOSE GONZALEZ GUADALUPE NO. C. 241190024 
<br>

### 26 de noviembre de 2026
 </div>
<br>
<div style="page-break-after: always;"></div>

--- 

## INTRODUCCION

 La migracion de una base de datos es el proceso de trasladar estructura, datos y logica desde un origen hacia un destino, conservando la integridad de la informacion y minimizando la interrupcion del servicio.

En esta práctica se realiza una migración lógica dentro de MariaDB desde la terminal de Ubuntu, tomando como base de origen `biblioteca` y trasladando su contenido hacia una nueva base llamada `biblioteca_nueva`, tambien a lo largo del proceso se genera un respaldo previo de seguridad se exporta la estructura y los datos de forma compatible con un nuevo nombre de base tambien se importa en el destino y se aplican pruebas de validación (conteos de filas, `CHECKSUM TABLE`, consulta a la vista `v_libros_autor` y verificación de clave foránea) para comprobar que la migración quedo completa.

<div style="page-break-after: always;"></div>

--- 

## DESARROLLO

**OBJETIVO.**

**`Migrar`** una base de datos completa hacia una base nueva usando solo **`MariaDB`** desde la terminal y validar que la migracion quedo integra.


**`REQUISITOS`**

- MariaDB instalado y en ejecucion
- Una terminal con acceso a un usuarioadministrador de MariaDB
- Una carpeta de trabajo
Se creó la carpeta de trabajo `practica2` desde la terminal.

```bash
mkdir practica2 && cd practica2
```
![captura](imagenes/mig1.png)

**ESCENARIO**
       
```
          |  mariadb-dump    |
biblioteca| -------------->  |biblioteca_nueva
(origen)  |  archivo.sql     |(destino)


```

1. **Crear la base datos de origen**

- Entrar a mariadb.
```bash
mariadb -u root -p
```
![captura](imagenes/mig2.png)

- Crear y seleccionar la base de datos biblioteca
```sql
 CREATE DATABASE biblioteca;
USE biblioteca;
```
![captura](imagenes/mig3.png)

- Se crean las tablas `autores` y `libros` con clave foránea y se inserta sus datos.
```sql
CREATE TABLE autores (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    pais VARCHAR(50)
);

CREATE TABLE libros (
    id INT AUTO_INCREMENT PRIMARY KEY,
    titulo VARCHAR(150) NOT NULL,
    anio INT,
    autor_id INT NOT NULL,
    FOREIGN KEY (autor_id) REFERENCES autores(id)
);

INSERT INTO autores (nombre, pais) VALUES
('Gabriel Garcia Marquez', 'Colombia'),
('Julio Cortazar', 'Argentina'),
('Octavio Paz', 'Mexico');

INSERT INTO libros (titulo, anio, autor_id) VALUES
('Cien anos de soledad', 1967, 1),
('El amor en los tiempos del colera', 1985, 1),
('Rayuela', 1963, 2),
('El laberinto de la soledad', 1950, 3);
```
![captura](imagenes/mig4.png)

- Crea la vista `v_libros_autor` uniendo `libros` y `autores`, muestra los 4 libros con su autor
```sql
CREATE VIEW v_libros_autor AS
SELECT l.titulo, l.anio, a.nombre AS autor
FROM libros l
JOIN autores a ON a.id = l.autor_id;

SELECT * FROM v_libros_autor;
```
![captura](imagenes/mig5.png)

- Salir
```sql
EXIT;
```
![captura](imagenes/mig6.png)

**`Resultado. la vista muestra los 4 libros con su autor`**


2. **Registrar los datos del origen (para comparar despues)**

- Consulta el número de filas y el checksum de las tablas `autores y libros` en biblioteca para guardar los valores iniciales y compararlos después de migrar.
```bash
 mariadb -u root -p -e"
SELECT COUNT(*) AS autores FROM biblioteca.autores;
SELECT COUNT(*) AS libros FROM biblioteca.libros;
CHECKSUM TABLE biblioteca.autores, biblioteca.libros;"
```
![captura](imagenes/mig7.png)

**`Resultado.`**
**`Filas en autores: 3    `** 
**`Filas en libros: 4    `** 
**`Checksum biblioteca.autores: 4192191419   `**  
**`Checksum biblioteca.libros: 1759993422  `** 


3. **Hacer un respaldo de seguridad antes de migrar**

- Se crea el respaldo completo de biblioteca en `respaldo_previo.sql`
```bash
mariadb-dump -u root -p --databases biblioteca > respaldo_previo.sql
```
![captura](imagenes/mig8.png)

-  Se verifica con `ls -lh` que el archivo se generó y su tamaño.
```bash
ls -lh respaldo_previo.sql
```
![captura](imagenes/mig9.png)

**`Siempre se respalda antes de migrar`**

4. **Exportar la base de datos**

- Se exporta sin la opcion `--databases` para que el archivo no cree ni use la base original y podamos importarlo con otro distinto nombre.
```bash
mariadb-dump -u root -p --single-transaction --routines --triggers --events biblioteca > biblioteca_migracion.sql
```
 ![captura](imagenes/mig10.png)

5. **Crear la base de datos de destino**

- se crea la base de datos `biblioteca_nueva`
```bash
mariadb -u root -p -e "CREATE DATABASE biblioteca_nueva;"
```
 ![captura](imagenes/mig11.png)

6. **Importar en el destino**

-  Importar en `biblioteca_nueva` la estructura, datos y vista guardados en `biblioteca_migracion.sql.`
```bash
mariadb -u root -p biblioteca_nueva < biblioteca_migracion.sql
```
![captura](imagenes/mig12.png)


7. **Validar la migracion**

7.1 **`Comparar conteos y checksum`**

- Comprueba el conteo de filas y el checksum de `autores` y `libros` en `biblioteca_nueva` para verificar que coincidan con el origen.
```bash
mariadb -u root -p -e "
SELECT COUNT(*) AS autores FROM biblioteca_nueva.autores;
SELECT COUNT(*) AS libros FROM biblioteca_nueva.libros;
CHECKSUM TABLE biblioteca_nueva.autores, biblioteca_nueva.libros;"
```
![captura](imagenes/mig13.png)

**`Resultado. 3 autores, 4 libros y 2 checksum`**

7.2  **`Verificar que si funciona`**
 
- Consulta la vista `v_libros_autor` en `biblioteca_nueva` para confirmar que muestra los 4 libros con su autor.
```bash
mariadb -u root -p -e "SELECT * FROM biblioteca_nueva.v_libros_autor;"
```
![captura](imagenes/mig14.png)

**`Resultado. los mismos 4 libros con su autor`**

7.3 **`Verificar la integridad referencial`**

- Intenta insertar un registro con un `autor_id` inexistente para comprobar que la clave foránea rechaza la operación y mantiene la integridad referencial
```bash
mariadb -u root -p -e "INSERT INTO biblioteca_nueva.libros (titulo, anio, autor_id) VALUES ('Prueba', 2020, 999);"
```
![captura](imagenes/mig15.png)
**`Resultado. error de clave foranea, esto confirma que la restriccion tambien se migro`**

7.4 **`Verificar la estructura`**

- Muestra la definición completa de la tabla `libros` en `biblioteca_nueva` en formato vertical para revisar columnas, tipos y llave foránea.
```bash
 mariadb -u root -p -e "SHOW CREATE TABLE biblioteca_nueva.libros\G"
```
![captura](imagenes/mig16.png)

8. **Registrar el resultado**

|COMPROBACION | ORIGEN | DESTINO | ¿COINCIDE?|
|-------------|--------|---------|-----------|
| Filas en autores | 3 | 3 | si |
| Filas en libros | 4 | 4 | si |
| Checksum autores | 4192191419 | 4192191419 |si |
| Checksum libros | 1759993422 | 1759993422 | si |
| Vista v_libros_autor funciona | si | si | si |
| Clave foránea activa | si | si | si |

 

**CONCLUSION**


En esta práctica aprendí cómo migrar una base de datos completa en MariaDB  tambien ahora se lo importante que es hacer un respaldo antes de empezar, exportar sin `--databases` para poder importar con otro nombre y verificar después con los conteos, el `CHECKSUM TABLE`, la vista y la clave foránea que todos los datos y restricciones se pasaron sin errores ni pérdidas.

 
