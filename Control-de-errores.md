**Usar el payload para los errores**

Todas las excepciones deben ser asignadas en un payload de error.
A continuación se muestra un ejemplo de cómo podría verse un payload de error en formato JSON:

`{
  "resultado": [
   {
    "mensajeUsuario": "Lo sentimos el recurso solicitado no existe",
    "mensajeInterno": "El modelo de auto no existe en la base de datos",
    "mensajeCodigo": 34,
    "mensajeInformacion": "http://dev.desarrollo.com/blog/api/v1/errores/12345"
   }
  ]
}`