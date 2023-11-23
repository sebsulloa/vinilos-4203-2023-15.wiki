# Resultados de pruebas


# 1. Pruebas Manuales
## 1.1. Sprint 1
### 1.1.1. Pruebas para la Funcionalidad de Listar Artistas

A continuación, se presenta la descripción junto con los resultados obtenidos de las pruebas manuales realizadas en las funcionalidades de **Listar Artistas** en distintas versiones de Android.

#### Pasos de la prueba

1. Abrir la aplicación.
2. Navegar a la sección Artistas.
3. Verificar que existan dos artistas: Juan Gabriel y Ruben Blades.
4. La foto y nombre completo de cada artista está disponible en el listado.

#### Resultados

| **Version de OS** | **Resultado** |
| --- | --- |
| Android Oreo 8.1 | Listado se mostró correctamente |
| Android Pie 9 | Listado se mostró correctamente |
| Android Q 10 | Listado se mostró correctamente |
| Android R 11 | Listado se mostró correctamente |
| Android S 12 | Listado se mostró correctamente |
| Android Tiramisu 13 | Listado se mostró correctamente |

#### Evidencia

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/b460e457-7aab-40cc-aff0-34974f52af04)

_Ilustración 1 Android 13_

### 1.1.2. Pruebas para la Funcionalidad de Listar Albums

A continuación, se presenta la descripción junto con los resultados obtenidos de las pruebas manuales realizadas en las funcionalidades de **Listar Álbumes** en distintas versiones de Android.

#### Pasos de prueba

1. Abrir la aplicación.
2. Navegar a la sección Álbumes.
3. Verificar que existan de Álbumes.
4. La caratula, nombre y genero de cada Álbum está disponible en el listado.

#### Resultados

| **Version de OS** | **Resultado** |
| --- | --- |
| Android Oreo 8.1 | Listado se mostró correctamente |
| Android Pie 9 | Listado se mostró correctamente |
| Android Q 10 | Listado se mostró correctamente |
| Android R 11 | Listado se mostró correctamente |
| Android S 12 | Listado se mostró correctamente |
| Android Tiramisu 13 | Listado se mostró correctamente |

#### Evidencia

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/ea43fbde-ac9b-4324-96a1-89d41007c410)

_Ilustración 2 Android 13_

### 1.1.3. Navegación entre funcionalidades

A continuación, se proporciona la descripción junto con los resultados obtenidos de las pruebas manuales llevadas a cabo para evaluar la navegabilidad entre las funciones en diversas versiones de Android.

#### Pasos

1. Abrir la aplicación.
2. Desde el listado de Álbumes es posible navegar a la sección de Artistas.
3. Desde el listado de Artistas es posible navegar a la sección de Álbumes.

#### Resultados

| **Versión de OS** | **Resultado** |
| --- | --- |
| Android Oreo 8.1 | Navegación correcta |
| Android Pie 9 | Navegación correcta |
| Android Q 10 | Navegación correcta |
| Android R 11 | Navegación correcta |
| Android S 12 | Navegación correcta |
| Android Tiramisu 13 | Navegación correcta |

## 1.2. Sprint 2
### 1.2.1. Pruebas para la Funcionalidad de Crear álbum Inválido
A continuación, se presenta la descripción junto con los resultados obtenidos de la prueba manual realizada sobre la funcionalidad de **Crear Álbumes** con datos inválidos. La prueba fue ejecutada en diferentes versiones de Android y se espera que se le informe al usuario el campo inválido y no se cree el álbum.
#### Pasos
1. Abrir la aplicación.
2. Navegar a la sección Álbumes.
3. Oprimir el botón de Create Album (+).
4. Diligenciar todos los campos menos el Name.
5. Oprimir el botón Create Album.
6. Validar la existencia de retroalimentación por parte de la app, indicando que el campo Name debe ser diligenciado.
7. Regresar al listado de Albums y validar la existencia del nuevo álbum.
#### Resultados
| **Version de OS** | **Resultado** |
| --- | --- |
| Android Oreo 8.1 | Album no fue creado, prueba correcta |
| Android Pie 9 | Album no fue creado, prueba correcta |
| Android Q 10 | Album no fue creado, prueba correcta |
| Android R 11 | Album no fue creado, prueba correcta |
| Android S 12 | Album no fue creado, prueba correcta |
| Android Tiramisu 13 | Album no fue creado, prueba correcta |
#### Evidencia
![WhatsApp Image 2023-11-15 at 4 33 28 PM (Small)](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/124001251/6ce86168-3488-445b-9254-ae2f911f8642)

### 1.2.2. Pruebas para la Funcionalidad de Crear álbum válido
A continuación, se presenta la descripción junto con los resultados obtenidos de la prueba manual realizada sobre la funcionalidad de **Crear Álbumes** con datos válidos. La prueba fue ejecutada en diferentes versiones de Android y se espera que el álbum se cree exitosamente y sea agregado al listado de Albums.

#### Pasos
1. Abrir la aplicación.
2. Navegar a la sección Álbumes.
3. Oprimir el botón de Create Album (+)
4. Diligenciar todos los campos.
5. Oprimir el botón Create Album.
5. Validar la existencia de retroalimentación por parte de la app, indicando que el Álbum fue creado exitosamente.

#### Resultados
| **Version de OS** | **Resultado** |
| --- | --- |
| Android Oreo 8.1 | Album fue creado, prueba correcta |
| Android Pie 9 | Album fue creado, prueba correcta |
| Android Q 10 | Album  fue creado, prueba correcta |
| Android R 11 | Album  fue creado, prueba correcta |
| Android S 12 | Album  fue creado, prueba correcta |
| Android Tiramisu 13 | Album  fue creado, prueba correcta |

#### Evidencia

![WhatsApp Image 2023-11-15 at 4 33 29 PM (Small)](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/124001251/ff13eb93-f6e4-4773-87c4-e0268d1f55d6)


### 1.2.3. Pruebas para la Funcionalidad de Listar Coleccionistas

A continuación, se presenta la descripción junto con los resultados obtenidos de la prueba manual realizada en la funcionalidad de **Listar Coleccionistas** en distintas versiones de Android.

#### Pasos de prueba

1. Abrir la aplicación.
2. Navegar a la sección de Coleccionistas.
3. Verificar que existan coleccionistas en el listado.
4. La imagen, nombre y correo de cada coleccionista debe estar disponible en el listado.
5. Girar la pantalla, el listado de coleccionistas deben verse de manera correcta.

#### Resultados
| **Version de OS** | **Resultado** |
| --- | --- |
| Android Oreo 8.1 | Listado se mostró correctamente |
| Android Pie 9 | Listado se mostró correctamente |
| Android Q 10 | Listado se mostró correctamente |
| Android R 11 | Listado se mostró correctamente |
| Android S 12 | Listado se mostró correctamente |
| Android Tiramisu 13 | Listado se mostró correctamente |

#### Evidencia
![WhatsApp Image 2023-11-15 at 4 33 29 PM (1) (Small)](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/124001251/758fb420-6ce1-4558-8a47-233ecc7e036e)

### 1.2.4. Pruebas para la Funcionalidad de Consultar la información detallada de un álbum

A continuación, se presenta la descripción junto con los resultados obtenidos de la prueba manual realizada en la funcionalidad de **Consultar la información detallada de un álbum** en distintas versiones de Android.

#### Pasos de prueba

1. Abrir la aplicación.
2. Navegar a la sección de Álbums.
3. Verificar que existan de albums en el listado.
3. Seleccionar el primer álbum en el listado.
4. Validar que se abra un nuevo _screen_ con el detalle del album: Release Date, Description, Genre, Record Label, Listado de Tracks, Listado de Artists.
5. Girar la pantalla, el mismo contenido debe estar visible.

#### Resultados
| **Version de OS** | **Resultado** |
| --- | --- |
| Android Oreo 8.1 | Información detallada correcta |
| Android Pie 9 | Información detallada correcta |
| Android Q 10 | Información detallada correcta |
| Android R 11 | Información detallada correcta|
| Android S 12 | Información detallada correcta |
| Android Tiramisu 13 | Información detallada correcta |
#### Evidencia

![WhatsApp Image 2023-11-15 at 4 33 29 PM (2) (Small)](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/124001251/63edb5e6-cd56-4e07-9ebb-9afee7e80b90)

## 1.3. Sprint 3
### 1.3.1. Pruebas para la Funcionalidad de Crear track válido
A continuación, se presenta la descripción junto con los resultados obtenidos de la prueba manual realizada sobre la funcionalidad de **Asociar track con álbum** con datos validos. La prueba fue ejecutada en diferentes versiones de Android.

#### Pasos
1. Abrir la aplicación.
2. Navegar a la sección Álbumes.
3. Seleccionar el primer álbum.
4. Presionar el action button para abrir la creación del track .
5. Diligenciar el formulario de creación del track.
6. Presionar el botón de crear.
7. Validar snackbar con mensaje exitoso es visible.

#### Resultados
| **Version de OS** | **Resultado** |
| --- | --- |
| Android Oreo 8.1 | Track creado, prueba correcta |
| Android Pie 9 | Track creado, prueba correcta |
| Android Q 10 | Track creado, prueba correcta |
| Android R 11 | Track creado, prueba correcta |
| Android S 12 | Track creado, prueba correcta |
| Android Tiramisu 13 | Track creado, prueba correcta |

#### Evidencia
![Captura de pantalla 2023-11-22 212218](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/43980173/aafe9f64-8e4f-4f2f-8abe-fc67d0d036d1)


### 1.3.2. Pruebas para la Funcionalidad de Consultar la información detallada de un artista

A continuación, se presenta la descripción junto con los resultados obtenidos de la prueba manual realizada en la funcionalidad de **Consultar la información detallada de un artista** en distintas versiones de Android.

#### Pasos de prueba

1. Abrir la aplicación.
2. Navegar a la sección de artistas.
3. Verificar que existan de artistas en el listado.
3. Seleccionar el primer artista en el listado.
4. Validar que se abra un nuevo _screen_ con el detalle del artista: Birth Date, Description y Listado de Albums.
5. Girar la pantalla, el mismo contenido debe estar visible.

#### Resultados
| **Version de OS** | **Resultado** |
| --- | --- |
| Android Oreo 8.1 | Información detallada correcta |
| Android Pie 9 | Información detallada correcta |
| Android Q 10 | Información detallada correcta |
| Android R 11 | Información detallada correcta|
| Android S 12 | Información detallada correcta |
| Android Tiramisu 13 | Información detallada correcta |

#### Evidencia

![Captura de pantalla 2023-11-22 213414](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/43980173/f6e80a37-d31a-439a-ba14-c207b819e777)


### 1.3.3. Pruebas para la Funcionalidad de Consultar la información detallada de un collecionista

A continuación, se presenta la descripción junto con los resultados obtenidos de la prueba manual realizada en la funcionalidad de **Consultar la información detallada de un coleccionista** en distintas versiones de Android.

#### Pasos de prueba

1. Abrir la aplicación.
2. Navegar a la sección de Coleccionistas.
3. Verificar que existan de coleccionistas en el listado.
3. Seleccionar el primer coleccionista en el listado.
4. Validar que se abra un nuevo _screen_ con el detalle del coleccionista: Phone number, Email y Listado de artistas favoritos.
5. Girar la pantalla, el mismo contenido debe estar visible.

#### Resultados
| **Version de OS** | **Resultado** |
| --- | --- |
| Android Oreo 8.1 | Información detallada correcta |
| Android Pie 9 | Información detallada correcta |
| Android Q 10 | Información detallada correcta |
| Android R 11 | Información detallada correcta|
| Android S 12 | Información detallada correcta |
| Android Tiramisu 13 | Información detallada correcta |

#### Evidencia

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/43980173/ec6b866e-2953-448c-bb93-98b571ac7aff)
  
# 2. Resultados pruebas E2E y unitarias (Funcionalidades SP1, SP2 y SP3)

## 2.1. Versión Oreo 8.1

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/43980173/a106795b-7689-4256-89d5-2771b075b25c)

Errores reportados en el repositorio: [Pruebas sobre ViewModel no están funcionando en Android 8 (Oreo) · Issue #41 · sebsulloa/vinilos-4203-2023-15 (github.com)](https://github.com/sebsulloa/vinilos-4203-2023-15/issues/41)


## 2.2. Versión Pie 9

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/43980173/a98e7029-c537-471e-9264-698e22379192)


## 2.3. Versión Q 10

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/43980173/0da1bfbe-8ae5-47e5-a2e9-c17afd3da7e7)


## 2.4. Versión R 11

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/43980173/b057e951-422f-4be4-8af4-fc863606faf4)


## 2.5. Versión S 12

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/43980173/0fc2b6d6-d58d-4db9-ba92-7cf882d0e69a)


## 2.6. Versión Tiramisu 13

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/43980173/f21ec15e-7870-463e-828c-116ca8723870)