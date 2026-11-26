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


### anexo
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

# Anexo 

 
* **`mariadb-dump`:** Herramienta de consola de MariaDB que genera respaldos lógicos en formato `.sql` con las instrucciones necesarias para recrear tablas, vistas, rutinas y datos.
* **`mariadb`:** Cliente de línea de comandos para conectarse al servidor MariaDB, ejecutar consultas y cargar archivos `.sql`.
* **`CHECKSUM TABLE`:** Consulta SQL que calcula un número de comprobación a partir de los datos de una tabla para verificar que dos copias sean exactamente iguales.
* **`--routines`, `--triggers` y `--events`:** Opciones de `mariadb-dump` que aseguran que también se exporten los procedimientos almacenados, disparadores y eventos programados.
* **`mariadb-backup`:** Herramienta para hacer respaldos físicos copiando directamente los archivos de datos; se usa cuando las bases son muy grandes.
* **`mariadb-import`:** Utilidad de terminal para importar archivos de texto con datos separados por comas o tabuladores (como CSV) hacia una tabla.
* **`Migración homogénea y heterogénea:`** La homogénea ocurre entre el mismo motor (por ejemplo, MariaDB a MariaDB), mientras que la heterogénea pasa datos entre motores distintos (como PostgreSQL, SQL Server u Oracle hacia MariaDB).
* **Estrategia Big Bang:** Consiste en detener el sistema, migrar toda la base de datos de una sola vez y cambiar al nuevo servidor.
* **`Replicación y corte (*cutover*):`** La replicación mantiene sincronizado el servidor destino con el origen en tiempo real; el corte es el momento en que se detienen cambios en el origen y se pasa la aplicación al destino.
* **`Integridad referencial (`FOREIGN KEY`):`** Regla que obliga a que un valor relacionado exista en la tabla principal antes de insertarse en la tabla secundaria (por ejemplo, que el `autor_id` de un libro exista en `autores`).
* **`charset` y `collation`:** El `charset` (como `utf8mb4`) define el conjunto de caracteres soportados (acentos, eñes, símbolos) y la `collation` define cómo se ordenan y comparan los textos.