# Cursores en SQL Server

## 1. Teoría de Cursores en SQL Server

Un **cursor** en SQL Server es un objeto que permite recorrer fila por fila los resultados de una consulta. Se usan cuando las operaciones basadas en conjuntos no son suficientes y necesitamos procesar filas de manera individual.

**Usos comunes de cursores:**

- Procesamiento de registros de forma iterativa.
- Aplicación de lógica condicional sobre cada fila.
- Realización de operaciones complejas que no se pueden resolver fácilmente con una sola consulta SQL.

### **Ventajas y Desventajas**

**Ventajas:**

- Permite manejar filas individualmente.
- Útil cuando la lógica no se puede implementar con consultas SQL estándar.

**Desventajas:**

- Pueden ser lentos en grandes volúmenes de datos.
- Ocupan más memoria y recursos del servidor.
- En muchos casos, pueden reemplazarse con operaciones basadas en conjuntos.

---

## 2. Sintaxis de un Cursor en SQL Server

```sql
-- Declaración del cursor
DECLARE nombre_cursor CURSOR FOR
SELECT columna1, columna2 FROM tabla;

-- Apertura del cursor
OPEN nombre_cursor;

-- Obtener la primera fila
FETCH NEXT FROM nombre_cursor INTO @variable1, @variable2;

-- Recorrer los datos mientras haya filas disponibles
WHILE @@FETCH_STATUS = 0
BEGIN
    -- Procesamiento de cada fila
    FETCH NEXT FROM nombre_cursor INTO @variable1, @variable2;
END

-- Cerrar y liberar el cursor
CLOSE nombre_cursor;
DEALLOCATE nombre_cursor;
```

---

## 3. Creación de Base de Datos y Datos de Prueba

```sql
-- Creación de la base de datos
CREATE DATABASE CursoresDB;
GO
USE CursoresDB;
GO

-- Creación de la tabla de cuentas bancarias
CREATE TABLE Cuentas (
    ID INT PRIMARY KEY IDENTITY,
    Usuario VARCHAR(50),
    Saldo DECIMAL(10,2)
);

-- Inserción de datos de prueba
INSERT INTO Cuentas (Usuario, Saldo) VALUES ('Juan', -100);
INSERT INTO Cuentas (Usuario, Saldo) VALUES ('Maria', 500);
INSERT INTO Cuentas (Usuario, Saldo) VALUES ('Carlos', 300);
INSERT INTO Cuentas (Usuario, Saldo) VALUES ('Luis', 200);
GO
```

---

## 4. Ejercicio Sencillo: Creación, Asignación, Recorrido y Finalización de un Cursor

### **Descripción:**
Este ejercicio muestra cómo crear un cursor, recorrerlo para leer datos de una tabla y mostrar cada fila en la consola.

```sql
-- Declaramos variables para almacenar los datos
DECLARE @Usuario VARCHAR(50), @Saldo DECIMAL(10,2);

-- Declaramos el cursor para recorrer la tabla Cuentas
DECLARE cursor_cuentas CURSOR FOR
SELECT Usuario, Saldo FROM Cuentas;

-- Abrimos el cursor
OPEN cursor_cuentas;

-- Obtenemos la primera fila
FETCH NEXT FROM cursor_cuentas INTO @Usuario, @Saldo;

-- Recorremos todas las filas
WHILE @@FETCH_STATUS = 0
BEGIN
    -- Mostramos los datos en la consola
    PRINT 'Usuario: ' + @Usuario + ', Saldo: ' + CAST(@Saldo AS VARCHAR);
    
    -- Obtenemos la siguiente fila
    FETCH NEXT FROM cursor_cuentas INTO @Usuario, @Saldo;
END

-- Cerramos y liberamos el cursor
CLOSE cursor_cuentas;
DEALLOCATE cursor_cuentas;
```

---

## 5. Ejercicio: Uso de un Cursor dentro de un Procedimiento Almacenado

### **Descripción:**
Este ejercicio encapsula un cursor dentro de un procedimiento almacenado para recorrer cuentas y mostrar sus saldos.

```sql
CREATE PROCEDURE MostrarCuentas
AS
BEGIN
    DECLARE @Usuario VARCHAR(50), @Saldo DECIMAL(10,2);
    DECLARE cursor_cuentas CURSOR FOR
    SELECT Usuario, Saldo FROM Cuentas;
    
    OPEN cursor_cuentas;
    FETCH NEXT FROM cursor_cuentas INTO @Usuario, @Saldo;
    
    WHILE @@FETCH_STATUS = 0
    BEGIN
        PRINT 'Usuario: ' + @Usuario + ', Saldo: ' + CAST(@Saldo AS VARCHAR);
        FETCH NEXT FROM cursor_cuentas INTO @Usuario, @Saldo;
    END
    
    CLOSE cursor_cuentas;
    DEALLOCATE cursor_cuentas;
END;
GO
-- Ejecutar el procedimiento
EXEC MostrarCuentas;
```

---

## 6. Ejercicio: Ajuste de Saldos Negativos

### **Descripción:**
Este ejercicio usa un cursor para tomar la cuenta de un usuario con saldo negativo y debitar fondos de otras cuentas hasta que su saldo sea positivo o cero.

```sql
CREATE PROCEDURE AjustarSaldosNegativos
AS
BEGIN
    DECLARE @ID INT, @Saldo DECIMAL(10,2);
    DECLARE cursor_negativos CURSOR FOR
    SELECT ID, Saldo FROM Cuentas WHERE Saldo < 0;
    
    OPEN cursor_negativos;
    FETCH NEXT FROM cursor_negativos INTO @ID, @Saldo;
    
    WHILE @@FETCH_STATUS = 0
    BEGIN
        -- Ajustamos los saldos aquí (lógica de ajuste a definir)
        PRINT 'Ajustando saldo para ID: ' + CAST(@ID AS VARCHAR);
        
        FETCH NEXT FROM cursor_negativos INTO @ID, @Saldo;
    END
    
    CLOSE cursor_negativos;
    DEALLOCATE cursor_negativos;
END;
GO
EXEC AjustarSaldosNegativos;
```

---

## 7. Ejercicio de Dificultad Media: Filtrar y Mover Registros Antiguos

### **Descripción:**
Este ejercicio mueve registros antiguos de la tabla `Cuentas` a una nueva tabla `CuentasAntiguas` si la fecha de registro es menor a la fecha proporcionada.

```sql
CREATE PROCEDURE MoverRegistrosAntiguos @FechaLimite DATE
AS
BEGIN
    IF NOT EXISTS (SELECT * FROM sys.tables WHERE name = 'CuentasAntiguas')
    BEGIN
        CREATE TABLE CuentasAntiguas (
            ID INT PRIMARY KEY,
            Usuario VARCHAR(50),
            Saldo DECIMAL(10,2),
            FechaRegistro DATE
        );
    END
    
    DECLARE @ID INT, @Usuario VARCHAR(50), @Saldo DECIMAL(10,2), @FechaRegistro DATE;
    DECLARE cursor_antiguos CURSOR FOR 
    SELECT ID, Usuario, Saldo, FechaRegistro FROM Cuentas WHERE FechaRegistro < @FechaLimite;
    
    OPEN cursor_antiguos;
    FETCH NEXT FROM cursor_antiguos INTO @ID, @Usuario, @Saldo, @FechaRegistro;
    
    WHILE @@FETCH_STATUS = 0
    BEGIN
        INSERT INTO CuentasAntiguas (ID, Usuario, Saldo, FechaRegistro) VALUES (@ID, @Usuario, @Saldo, @FechaRegistro);
        DELETE FROM Cuentas WHERE ID = @ID;
        FETCH NEXT FROM cursor_antiguos INTO @ID, @Usuario, @Saldo, @FechaRegistro;
    END
    
    CLOSE cursor_antiguos;
    DEALLOCATE cursor_antiguos;
END;
GO
EXEC MoverRegistrosAntiguos '2023-01-01';
```

---

