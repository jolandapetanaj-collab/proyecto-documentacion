# APIs REST

Una API permite que dos programas hablen entre ellos.
REST es una forma muy usada de crear APIs en la web.

## Métodos principales

- **GET:** pide datos.
- **POST:** crea datos nuevos.
- **PUT:** actualiza datos.
- **DELETE:** borra datos.

## Un ejemplo

En la web de una clínica veterinaria:

1. La página pide las citas con GET.
2. El servidor busca las citas en la base de datos.
3. El servidor envía la respuesta en formato JSON.

## Códigos de respuesta

- **200:** todo ha ido bien.
- **404:** no se ha encontrado.
- **500:** hay un error en el servidor.

## Más información

- [Métodos HTTP en MDN](https://developer.mozilla.org/es/docs/Web/HTTP/Methods) 

## Ejemplo de respuesta en JSON

```json
{
  "mascota": "Luna",
  "fecha": "2027-01-15",
  "hora": "10:30"
}
```