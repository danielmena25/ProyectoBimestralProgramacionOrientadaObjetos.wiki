# UNIVERSIDAD TECNICA PARTICULAR DE LOJA
### COMPUTACIÓN
### Trabajo realizo por: Adrián Alessandro Rivera Cueva, Carlos Daniel Escudero Mena.
|      Tag      |   Descripción   |     Uso      |     Versión  |
| ------------- | -------------   | ------------ | ------------ |
|    @author    | Nombre del desarrollador | nombre_autor | 1.0 |
|    @version   | Versión del método o clase | versión  | 1.0 |
|    @param     | Definición de un parámetro de un método, es requerido para todos los parámetros del método | nombre_parametro descripción |  1.0 |
|    @return	| Informa de lo que devuelve el método, no se puede usar en constructores o métodos "void" | descripción | 1.0 |
|    @throws    | Excepción lanzada por el método, posee un sinónimo de nombre @exception | nombre_clase descripción | 1.2 |
|    @see       | Asocia con otro método o clase | referencia (#método(); clase#método(); paquete.clase; paquete.clase#método()) | 1.0 |
|    @since     | Especifica la versión del producto | 	indicativo numerico | 1.2 |
|    @serial    | Describe el significado del campo y sus valores aceptables. Otras formas válidas son @serialField y @serialData | campo_descripcion | 1.2 |
|    @deprecated | Indica que el método o clase es antigua y que no se recomienda su uso porque posiblemente desaparecerá en versiones posteriores | descripción | 1.0 |
###### /**
  * Inserta un título en la clase descripción.
  * Al ser el título obligatorio, si es nulo o vacío se lanzará
  * una excepción.
  *
  * @param titulo El nuevo título de la descripción.
  * @throws IllegalArgumentException Si titulo es null, está vacío o contiene sólo espacios.

  */ ######

 ###### public void setTitulo (String titulo) throws IllegalArgumentException
 {
   if (titulo == null || titulo.trim().equals(""))
   {
       throw new IllegalArgumentException("El título no puede ser nulo o vacío");
   }
   else
   {
       this.titulo = titulo;
   }
 } ######
