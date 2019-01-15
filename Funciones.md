# Funciones

En esta página se va a listar todas las rutas posibles con sus metodos.

1. [Inmueble](#inmueble)
2. [Inquilino](#inquilino)
3. Propietario

## Inmueble

### `GET /api/inmueble`
En esta ruta se obtiene una lista JSON de todos los inmuebles que existan en la base de datos.
Por ejemplo:  

    GET /api/inmueble
    
    {
      inmuebles: [
        {
          multimedia: [ ],
          _id: "5c2d1d07fb709f0017fe6ff1",
          direccion: "Llena ",
          numero: 29,
          poblacion: "Tivissa",
          renta: 500,
          __v: 0
        },
      ...]
    }

### `GET /api/inmueble/{id}`
En esta ruta se obtiene una lista JSON con el inmueble que le corresponde la ID proporcionada.
Por Ejemplo:

    GET /api/inmueble/5c2d40d934a6100017eeb873
    
    {
      multimedia: [ ],
      _id: "5c2d40d934a6100017eeb873",
      direccion: "Llena ",
      numero: 6,
      cp: 43746,
      poblacion: "Tivissa",
      provincia: "Tarragona",
      renta: 1250,
      __v: 0
    }

### `POST /api/inmueble`
En esta ruta podemos agregar inmuebles nuevos. La respuesta del servidor será la de un mensaje que nos informará si se añadido correctamente o si ha habido algún error. Si no ha habido ningún tipo de error a parte del mensaje se devuelve el objeto creado.

Respuesta:

    POST /api/inmueble
    {
        message:"",
        inmuebleinserted:{...}
    }

Schema del modelo inmueble:

    {
        direccion:String,
        numero:Number,
        piso:Number,
        puerta:String,
        cp:Number,
        bloque:String,
        escalera:String,
        poblacion:String,
        provincia:String,
        num_habitaciones:Number,
        num_banyos:Number,
        renta_gestion:Number,
        renta:Number,
        tipo:String,
        propietario:{type:Schema.Types.ObjectId, ref:'Propietario'},
        fianza:Schema.Types.Decimal128,
        metodo_pago:String,
        estancia_minima:Number,
        estancia_maxima:Number,
        reglas_propietario:String,
        perfil:String,
        idiomas:String,
        verificado:Boolean,
        caracteristicas:String,
        latitud:Schema.Types.Decimal128,
        longitud:Schema.Types.Decimal128,
        descripcion:String,
        visible:Boolean,
        multimedia:[{type:String}]
    }

### `PUT /api/inmueble/{id}`
Esta ruta se utiliza para actualizar los datos de un inmueble especificado por su ID. Como respuesta se obtiene un mensaje, dándonos información sobre la operación realizada y el objeto que hemos actualizado.

Respuesta:

    {
        message:"",
        inmuebleupdated:{}
    }

### `DELETE /api/inmueble/{id}`
Esta ruta se utiliza para borrar un inmueble especificando su ID. Y nos devuelve como respuesta un mensaje si se ha borrado el objeto o si ha habido un error.

Respuesta:

    {
        message:""
    }

## Inquilino