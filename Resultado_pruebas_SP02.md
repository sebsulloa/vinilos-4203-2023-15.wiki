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

  1.
## Versión Pie 9

| **Prueba** | **Resultado** |
| --- | --- |
| **Álbumes E2E** | ![](RackMultipart20231114-1-3jekil_html_d08a0a6e8c6768e2.png) |
| **Artistas E2E** | ![](RackMultipart20231114-1-3jekil_html_aaf8960a865df5de.png) |
| **Álbumes Unitarias sobre ViewModel** | ![](RackMultipart20231114-1-3jekil_html_c2f9791541892e75.png) |
| **Artistas Unitarias sobre ViewModel** | ![](RackMultipart20231114-1-3jekil_html_a53e3dffbb1701f2.png) |

  1.
## Versión Q 10

| **Prueba** | **Resultado** |
| --- | --- |
| **Álbumes E2E** | ![](RackMultipart20231114-1-3jekil_html_b9939f8f41245dab.png) |
| **Artistas E2E** | ![](RackMultipart20231114-1-3jekil_html_1f3b35e595231e3e.png) |
| **Álbumes Unitarias sobre ViewModel** | ![](RackMultipart20231114-1-3jekil_html_35416568f045ba86.png) |
| **Artistas Unitarias sobre ViewModel** | ![](RackMultipart20231114-1-3jekil_html_1c98c5cec6915cfe.png) |

  1.
## Versión R 11

| **Prueba** | **Resultado** |
| --- | --- |
| **Álbumes E2E** | ![](RackMultipart20231114-1-3jekil_html_f7d252086ad77d53.png) |
| **Artistas E2E** | ![](RackMultipart20231114-1-3jekil_html_fa9a95f2f24af370.png) |
| **Álbumes Unitarias sobre ViewModel** | ![](RackMultipart20231114-1-3jekil_html_487c8d64936e08da.png) |
| **Artistas Unitarias sobre ViewModel** | ![](RackMultipart20231114-1-3jekil_html_a66eb388e2c909e.png) |

  1.
## Versión S 12

| **Prueba** | **Resultado** |
| --- | --- |
| **Álbumes E2E** | ![](RackMultipart20231114-1-3jekil_html_4607715fd8d5097.png) |
| **Artistas E2E** | ![](RackMultipart20231114-1-3jekil_html_d8803eea5c1f983.png) |
| **Álbumes Unitarias sobre ViewModel** | ![](RackMultipart20231114-1-3jekil_html_91ca6316bce51879.png) |
| **Artistas Unitarias sobre ViewModel** | ![](RackMultipart20231114-1-3jekil_html_b9663c6c1f834137.png) |

  1.
## Versión Tiramisu 13

| **Prueba** | **Resultado** |
| --- | --- |
| **Álbumes E2E** | ![](RackMultipart20231114-1-3jekil_html_b291301fc7fb1f4f.png) |
| **Artistas E2E** | ![](RackMultipart20231114-1-3jekil_html_dab3e4d7799a8c41.png) |
| **Álbumes Unitarias sobre ViewModel** | ![](RackMultipart20231114-1-3jekil_html_5c08bc3054a7de8e.png) |
| **Artistas Unitarias sobre ViewModel** | ![](RackMultipart20231114-1-3jekil_html_d7e04c7a3c21917d.png) |