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


### CUESTIONARIO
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

# Cuestionario: Migración de bases de datos en MariaDB

### 1. ¿Por qué se hace un respaldo antes de migrar?
Para tener una copia de seguridad que permita recuperar toda la base de datos en caso de que ocurra algún error, corte o pérdida de información durante la migración.

### 2. ¿Para qué sirve la opción `--single-transaction`?
Sirve para hacer la exportación dentro de una sola transacción consistente   tomando una copia exacta de ese momento sin bloquear las tablas para lectura o escritura mientras se genera el respaldo.

### 3. ¿Qué diferencia hay entre exportar con y sin `--databases`?
* **Con `--databases`:** El archivo `.sql` incluye `CREATE DATABASE` y `USE`así que al importarlo crea y usa la base con su nombre original.
* **Sin `--databases`:** El archivo `.sql` exporta solo las tablas, vistas y datos sin incluir el nombre de la base lo que permite importarlo dentro de una base nueva con otro nombre como `biblioteca_nueva`.

### 4. ¿Qué dos pruebas permiten confirmar que los datos migraron sin pérdidas?
1. Comparar el conteo de registros `SELECT COUNT(*)` en el origen y en el destino.
2. Comparar el valor de `CHECKSUM TABLE` de cada tabla en el origen y en el destino para comprobar que el contenido es idéntico.

### 5. Si el destino estuviera en otro servidor, ¿qué paso adicional sería necesario?
Habría que transferir el archivo `.sql` al servidor destino  antes de importarlo o enviarlo directamente por red conectando el cliente `mariadb` a la dirección del otro servidor con `-h`.