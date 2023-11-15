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
6. Regresar al listado de Albums y validar la existencia del nuevo álbum.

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

  
# 2. Resultados pruebas E2E y unitarias

## 2.1. Versión Oreo 8.1

| **Prueba** | **Resultado** |
| --- | --- |
| **Álbumes E2E** |  ![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/4ed63e2e-2218-4b3e-b009-4d37d5c728e9)|
| **Artistas E2E** | ![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/e1dad417-6ee4-41ba-849a-b4704ba98533) |
| **Álbumes Unitarias sobre ViewModel** |![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/2e19fdd8-8106-4190-9e1f-6dca611a7a0a)|
| **Artistas Unitarias sobre ViewModel** | ![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/04aa37d7-675e-4483-b6f8-822f5712a6c5)|

Errores reportados en el repositorio: [Pruebas sobre ViewModel no están funcionando en Android 8 (Oreo) · Issue #41 · sebsulloa/vinilos-4203-2023-15 (github.com)](https://github.com/sebsulloa/vinilos-4203-2023-15/issues/41)


## 2.2. Versión Pie 9

| **Prueba** | **Resultado** |
| --- | --- |
| **Álbumes E2E** |![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/c6cc21e3-41e5-4100-9b20-5e136d20a1a1)|
| **Artistas E2E** |![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/b38ed678-4a71-4501-acf4-7a11fb391f82)|
| **Álbumes Unitarias sobre ViewModel** |![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/c56d1527-dddd-4ef6-8a49-eb2e17438a38)|
| **Artistas Unitarias sobre ViewModel** |![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/074ffdb3-4321-4bdb-a1b4-5b2bdf037af2)|


## 2.3. Versión Q 10

| **Prueba** | **Resultado** |
| --- | --- |
| **Álbumes E2E** | ![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/b4b99ef8-f8b7-4eb2-a0be-93f431c89102) |
| **Artistas E2E** | ![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/0ff919e9-ce0a-4b5c-a11a-0268ca5d7a6c) |
| **Álbumes Unitarias sobre ViewModel** | ![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/4ec9b7ce-9222-4347-a3eb-b1c94a333188) |
| **Artistas Unitarias sobre ViewModel** | ![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/aa79febc-e4be-4397-87a3-46f824255b6d) |


## 2.4. Versión R 11

| **Prueba** | **Resultado** |
| --- | --- |
| **Álbumes E2E** | ![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/e06cc2b2-df83-400d-a239-220c54aefbdd) |
| **Artistas E2E** | ![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/4c775744-2568-4297-abec-6667ff81011b) |
| **Álbumes Unitarias sobre ViewModel** | ![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/339cfa5b-2782-4c04-bf85-ec94183d34c8) |
| **Artistas Unitarias sobre ViewModel** | ![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/fd4643e5-d945-4d97-bdc2-0f852fa988db) |


## 2.5. Versión S 12

| **Prueba** | **Resultado** |
| --- | --- |
| **Álbumes E2E** | ![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/48a42c86-157b-4eaf-ad95-1db72e0a889c) |
| **Artistas E2E** | ![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/f06777fe-c968-4e29-ace0-c6074ddd69c6) |
| **Álbumes Unitarias sobre ViewModel** | ![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/de5a23d9-a712-4afe-a6bd-7bed07bea0c1) |
| **Artistas Unitarias sobre ViewModel** | ![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/e490a821-e711-4205-945f-8da3f4ffe71f) |


## 2.6. Versión Tiramisu 13

| **Prueba** | **Resultado** |
| --- | --- |
| **Álbumes E2E** | ![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/d228a428-2d96-4e0d-802a-a0058de3e033) |
| **Artistas E2E** | ![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/c25daea0-c166-4f48-a8e6-233fde068550) |
| **Álbumes Unitarias sobre ViewModel** | ![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/c4c30c40-2859-4654-9274-0b54a6cc60f7) |
| **Artistas Unitarias sobre ViewModel** | ![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/6fd95d11-63e6-4594-b5bf-99e4e9b2da7f) |