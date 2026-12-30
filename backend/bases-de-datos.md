# Bases de datos

Una base de datos guarda la información de una web de forma ordenada.
Por ejemplo, los clientes y las citas de una clínica veterinaria.

## Tipos de bases de datos

- **Relacionales:** guardan los datos en tablas. Ejemplos: MySQL y PostgreSQL.
- **No relacionales:** guardan los datos de otras formas, como documentos. Ejemplo: MongoDB.

## Operaciones básicas

1. **Crear:** añadir un dato nuevo.
2. **Leer:** buscar un dato.
3. **Actualizar:** cambiar un dato.
4. **Borrar:** eliminar un dato.

Estas cuatro operaciones se llaman **CRUD**.

## Más información

- [MySQL](https://www.mysql.com)
- [MongoDB](https://www.mongodb.com) 

## Ejemplo

Esta consulta busca todas las citas de hoy:

```sql
SELECT * FROM citas WHERE fecha = CURRENT_DATE;
```