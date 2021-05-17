## Errores comunes a encontrar:

**¿No me importo la bibloteca HTTP: Volley, luego de clonarlo y haberlo importado desde GitHub?**

1 - Vale, tranquilo.. lo más posible es que GitHub no me suba este modulo de biblioteca 
importado desde GitHub, por lo que tenes que agregar la dependencia de Volley al archivo **build.gradle** de tu app: 

    dependencies {
       
        implementation 'com.android.volley:volley:1.1.1'
    }
    

2 - También puedes clonar el repositorio de Volley y configurarlo como un proyecto de biblioteca: 

` git clone https://github.com/google/volley`

Luego importa la fuente descargada al proyecto de tu app como un módulo de biblioteca de Android, [como se describe en Cómo crear una biblioteca de Android](https://developer.android.com/studio/projects/android-library?hl=es)
