# Practica 2 migracion de una BD en MariaDB
 Alumno: Yamiel Meza Galindo
 Docente: Diego Alberto Paredes Bollas 

 26/11/26

 ---

 # Introduccion 
 Migrar una base de datos completa (estructura, datos y vista) hacia una base nueva usando solo MariaDB desde la terminal, y validar que la migración quedó íntegra.

 ---

# Paso 1. Crear la base de datos de origen
 ya que creamos la bd nueba y insertamos informacion nos vamos a salir 
![img 1](image.png)

---

### Paso 2. Registrar los datos del origen (para comparar después)
 este comando nos va a dar la salido de 3 autores, 4 libros y un valor de Checksum para cada tabla.
![img 2](image-1.png)

---

### Paso 3. Hacer un respaldo de seguridad antes de migrar

lo que se hizo aqui fue hacer una copia de seguridad antes de hacer una migracion

![img 3](image-2.png)

// nota; Regla de oro, siempre se respalda antes de migrar.

---

### Paso 4. Exportar la base de datos

aqui se hace un respaldo con ciertas caracteristicas manteniendo su funcionalidad

![img 4](image-3.png)

mariadb-dump: Hace el respaldo.
-u root: Usa el usuario root.
-p: Pide contraseña.
--single-transaction: Mantiene la consistencia de los datos.
--routines: Guarda procedimientos y funciones.
--triggers: Guarda disparadores.
--events: Guarda eventos programados.
biblioteca: Base de datos a respaldar.
'>' : Envía el resultado a un archivo.
biblioteca_migracion.sql : Archivo que contendrá el respaldo.

---

### Paso 5. Crear la base de datos de destino

aqui estamos creando una basde de datos y al parecer esta va a hcer la que se utilizara para el destino de la migracion

![img 5](image-4.png)

---

### Paso 6. Importar en el destino

aqui ya estamos migrando la bd de biblioteca a la nueba bd que creamos 
![img 6](image-5.png)

---

### Paso 7. Validar la migración

### 7.1 Comparar conteos y checksum
Primero cuenta los registros de las tablas autores y libros mediante COUNT(*)
 Posteriormente utiliza CHECKSUM TABLE para generar valores de comprobación que permiten verificar la integridad de los datos después de una migración


![img 7.1](image-6.png)

---

### 7.2 Verificar que la vista funciona

aqui nos esta mostrando que si funciona la consulta 

![img 7.2](image-7.png)

---

### 7.3 Verificar la integridad referencial
 aqui no entiendo bien el por que salio ese error pero quiere decir que esta bien 
![img 7.3](image-8.png)

Resultado esperado: error de clave foránea. Esto confirma que la restricción también se migró.

---

### 7.4 Verificar la estructura

asi es como mostro la estructura 
![img 7.4](image-9.png)

---

### Paso 8. Registrar el resultado


|comprobacion|origen| destini|¿coincide?|
|------------|------|--------|----------|
|filas autores|3|3 |si
|filas en libros|4| 4|si
|checksum autores|4192191419 |4192191419 |si
|checksum libros|1759993422 |1759993422 |si
|vista v_libros_autor funciona|si |si |si
| Clave foránea activa|si |si | si



---


 # Conclucion 

 si podudimos hacer una migracion correcta 