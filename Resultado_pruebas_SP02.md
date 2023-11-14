# Resultados de pruebas


# 1. Pruebas Manuales
## 1.1. Pruebas para la Funcionalidad de Listar Artistas

A continuación, se presenta la descripción junto con los resultados obtenidos de las pruebas manuales realizadas en las funcionalidades de **Listar Artistas** en distintas versiones de Android.

### Pasos de la prueba

1. Abrir la aplicación.
2. Navegar a la sección Artistas.
3. Verificar que existan dos artistas: Juan Gabriel y Ruben Blades.
4. La foto y nombre completo de cada artista está disponible en el listado.

### Resultados

| **Version de OS** | **Resultado** |
| --- | --- |
| Android Oreo 8.1 | Listado se mostró correctamente |
| Android Pie 9 | Listado se mostró correctamente |
| Android Q 10 | Listado se mostró correctamente |
| Android R 11 | Listado se mostró correctamente |
| Android S 12 | Listado se mostró correctamente |
| Android Tiramisu 13 | Listado se mostró correctamente |

### Evidencia

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/b460e457-7aab-40cc-aff0-34974f52af04)

_Ilustración 1 Android 13_

## 1.2. Pruebas para la Funcionalidad de Listar Albums

A continuación, se presenta la descripción junto con los resultados obtenidos de las pruebas manuales realizadas en las funcionalidades de **Listar Álbumes** en distintas versiones de Android.

### Pasos de prueba

1. Abrir la aplicación.
2. Navegar a la sección Álbumes.
3. Verificar que existan 4 Álbumes.
4. La caratula, nombre y genero de cada Álbum está disponible en el listado.

### Resultados

| **Version de OS** | **Resultado** |
| --- | --- |
| Android Oreo 8.1 | Listado se mostró correctamente |
| Android Pie 9 | Listado se mostró correctamente |
| Android Q 10 | Listado se mostró correctamente |
| Android R 11 | Listado se mostró correctamente |
| Android S 12 | Listado se mostró correctamente |
| Android Tiramisu 13 | Listado se mostró correctamente |

### Evidencia

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/ea43fbde-ac9b-4324-96a1-89d41007c410)

_Ilustración 2 Android 13_

## 1.3. Navegación entre funcionalidades

A continuación, se proporciona la descripción junto con los resultados obtenidos de las pruebas manuales llevadas a cabo para evaluar la navegabilidad entre las funciones en diversas versiones de Android.

### Pasos

1. Abrir la aplicación.
2. Desde el listado de Álbumes es posible navegar a la sección de Artistas.
3. Desde el listado de Artistas es posible navegar a la sección de Álbumes.

### Resultados

| **Versión de OS** | **Resultado** |
| --- | --- |
| Android Oreo 8.1 | Navegación correcta |
| Android Pie 9 | Navegación correcta |
| Android Q 10 | Navegación correcta |
| Android R 11 | Navegación correcta |
| Android S 12 | Navegación correcta |
| Android Tiramisu 13 | Navegación correcta |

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
| **Álbumes E2E** |
![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/b4b99ef8-f8b7-4eb2-a0be-93f431c89102)
|
| **Artistas E2E** |
![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/0ff919e9-ce0a-4b5c-a11a-0268ca5d7a6c)
|
| **Álbumes Unitarias sobre ViewModel** |
![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/4ec9b7ce-9222-4347-a3eb-b1c94a333188)
|
| **Artistas Unitarias sobre ViewModel** |
![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/aa79febc-e4be-4397-87a3-46f824255b6d)
|


## 2.4. Versión R 11

| **Prueba** | **Resultado** |
| --- | --- |
| **Álbumes E2E** |
![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/e06cc2b2-df83-400d-a239-220c54aefbdd)
|
| **Artistas E2E** |
![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/4c775744-2568-4297-abec-6667ff81011b)
|
| **Álbumes Unitarias sobre ViewModel** |
![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/339cfa5b-2782-4c04-bf85-ec94183d34c8)
|
| **Artistas Unitarias sobre ViewModel** |
![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/fd4643e5-d945-4d97-bdc2-0f852fa988db)
|


## 2.5. Versión S 12

| **Prueba** | **Resultado** |
| --- | --- |
| **Álbumes E2E** |
![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/48a42c86-157b-4eaf-ad95-1db72e0a889c)
|
| **Artistas E2E** |
![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/f06777fe-c968-4e29-ace0-c6074ddd69c6)
|
| **Álbumes Unitarias sobre ViewModel** |
![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/de5a23d9-a712-4afe-a6bd-7bed07bea0c1)
|
| **Artistas Unitarias sobre ViewModel** |
![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/e490a821-e711-4205-945f-8da3f4ffe71f)
|


## 2.6. Versión Tiramisu 13

| **Prueba** | **Resultado** |
| --- | --- |
| **Álbumes E2E** |
![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/d228a428-2d96-4e0d-802a-a0058de3e033)
|
| **Artistas E2E** |
![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/c25daea0-c166-4f48-a8e6-233fde068550)
|
| **Álbumes Unitarias sobre ViewModel** |
![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/c4c30c40-2859-4654-9274-0b54a6cc60f7)
|
| **Artistas Unitarias sobre ViewModel** |
![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/6fd95d11-63e6-4594-b5bf-99e4e9b2da7f)
|