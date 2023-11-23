

# Estrategia de pruebas

# 1. Aplicación Bajo Pruebas

##   1.1. **Nombre de la aplicación:** 
Vinilos

##   1.2. **Versión:**
 3.0

##   1.3. **Descripción:** 
Vinilos es una aplicación móvil que brinda a sus usuarios información musical. Principalmente muestra información sobre álbumes de música, canciones, artistas y coleccionistas de canciones.

##   1.4. **Funcionalidades Core**

- Ver listado de álbumes
- Ver listado de artistas
- Ver listado de colleccionistas
- Consultar la información detallada de un álbum
- Consultar la información detallada de un artista
- Consultar la información detallada de un coleccionista
- Crear un álbum
- Asociar un track a un álbum

##  1.5. **Diagrama de clases**

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/9dc14f89-1f18-4a3b-bedb-bb835f942acb)


##   1.6. **Diagrama de componentes**

![Vinilos Architecture-Component Diagram drawio](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/43980173/1655cc28-fcfb-4eef-b94b-2941e984072e)


##   1.7. **Diagrama de despliegue**

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/e181438e-f3db-42d9-97de-374baf766199)


# 2. Contexto de la estrategia de pruebas

  
## 2.1. Objetivos

- Identificar errores en la funcionalidad de listar álbumes.
- Identificar errores en la funcionalidad de listar artistas.
- Identificar errores en la funcionalidad de listar Coleccionistas.
- Identificar errores en la funcionalidad de consultar la información detallada de un álbum.
- Identificar errores en la funcionalidad de consultar la información detallada de un artista.
- Identificar errores en la funcionalidad de consultar la información detallada de un coleccionista.
- Identificar errores en la funcionalidad de crear un álbum
- Identificar errores en la funcionalidad de asociar un track a un álbum.
- Implementar pruebas unitarias para las 8 funcionalidades mencionadas en los anteriores objetivos. Estas deben cubrir al menos el 40% del código correspondiente, con el fin de mejorar la calidad y la fiabilidad de la APP.
- Identificar problemas de accesibilidad relacionados con textos, colores, imágenes y descripciones.

  
## 2.2. Duración de la iteración de pruebas

### Sprint 1
Para la primera iteración de pruebas en el **sprint 1**, se contará con 4 horas diarias entre los días 30 de octubre y 3 de noviembre.
### Sprint 2
Para la segunda iteración de pruebas en el **sprint 2**, se contará con 4 horas diarias entre los días 13 de noviembre y 17 de noviembre.
### Sprint 3
Para la tercera iteración de pruebas en el **sprint 3**, se contará con 4 horas diarias entre los días 27 de noviembre y 1 de diciembre.
  
## 2.3. Presupuesto para pruebas

    
### 2.3.1 Recursos Humanos

Durante el periodo de pruebas se contará con 4 ingenieros profesionales con un tiempo disponible de 4 horas/persona. Cada ingeniero cuenta con experiencia en desarrollo de software y ejecución de pruebas manuales y automatizadas a partir de lo visto en el curso de pruebas automatizadas.

    
### 2.3.2. Recursos Computacionales

Cada ingeniero cuenta con su computadora y móvil personal, a su vez también se cuenta alternativamente con emuladores móviles otorgados por Android en caso de ser requerido.

Para el periodo de pruebas se obtiene un cálculo total de 4 horas/máquina/día, cada máquina cuenta con especificaciones similares a las siguientes, las cuales brindan el rendimiento suficiente para correr las pruebas en una instancia local de aplicación.

En la siguiente tabla se encuentra la especificación de los recursos computacionales:

| **Computadoras personales** | **Dispositivos móviles** |
| --- | --- |
| ![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/338cbd2d-4fec-4a6c-895b-c6d5b28851d4)|![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/f2c1ff15-374c-4a78-8504-4a8a619e2e38)|
 

En cuando a la especificación de los emuladores Android, se utilizarán en versión de Android igual o mayor a 8.0 (Oreo) y Pixel igual o mayor a 2 (Oreo).

  
## 2.4. TNT (Técnicas, Niveles y Tipos) de pruebas

### Sprint 1
| Nivel  | **Tipo** | **Técnica** | **Objetivo** |
| --- | --- | --- | --- |
| **Unidad** | Funcional  | Pruebas unitarias (Instrumentales) | Implementar pruebas unitarias para el listado de álbumes y artistas que cubran al menos el 40% del código correspondiente, con el fin de mejorar la calidad y la fiabilidad de la APP. |
| **Integración** | Funcional  | Pruebas E2E,API de automatización: Compose Test  | Identificar errores en la funcionalidad de listar álbumes |
| **Integración** | Funcional  | Pruebas E2E,API de automatización: Compose Test | Identificar errores en la funcionalidad de listar artistas |
| **Sistema** | Funcional | Pruebas manuales  | Identificar errores en la funcionalidad de listar álbumes |
| **Sistema** | Funcional | Pruebas manuales  | Identificar errores en la funcionalidad de listar artistas |
### Sprint 2
| Nivel  | **Tipo** | **Técnica** | **Objetivo** |
| --- | --- | --- | --- |
| **Unidad** | Funcional  | Pruebas unitarias (Instrumentales) | Implementar pruebas unitarias para las funcionalidades: Listar coleccionistas, Crear un álbum y Consultar la información detallada de un álbum. Deben cubrir al menos el 40% del código correspondiente, con el fin de mejorar la calidad y la fiabilidad de la APP. |
| **Integración** | Funcional  | Pruebas E2E,API de automatización: Compose Test  | Identificar errores en la funcionalidad de listar coleccionistas|
| **Integración** | Funcional  | Pruebas E2E,API de automatización: Compose Test | Identificar errores en la funcionalidad de Crear un álbum |
| **Integración** | Funcional  | Pruebas E2E,API de automatización: Compose Test | Identificar errores en la funcionalidad de Consultar la información detallada de un álbum |
| **Sistema** | Funcional | Pruebas manuales  | Identificar errores en la funcionalidad de listar coleccionistas |
| **Sistema** | Funcional | Pruebas manuales  | Identificar errores en la funcionalidad de Crear un álbum |
| **Sistema** | Funcional | Pruebas manuales  | Identificar errores en la funcionalidad de Consultar la información detallada de un álbum |

### Sprint 3
| Nivel  | **Tipo** | **Técnica** | **Objetivo** |
| --- | --- | --- | --- |
| **Unidad** | Funcional  | Pruebas unitarias (Instrumentales) | Implementar pruebas unitarias para las funcionalidades: Consultar la información detallada de un artista, Consultar la información detallada de un coleccionista y Asociar un track a un álbum. Deben cubrir al menos el 40% del código correspondiente, con el fin de mejorar la calidad y la fiabilidad de la APP. |
| **Integración** | Funcional  | Pruebas E2E,API de automatización: Compose Test  | Identificar errores en la funcionalidad de Consultar la información detallada de un artista|
| **Integración** | Funcional  | Pruebas E2E,API de automatización: Compose Test | Identificar errores en la funcionalidad de Consultar la información detallada de un coleccionista |
| **Integración** | Funcional  | Pruebas E2E,API de automatización: Compose Test | Identificar errores en la funcionalidad de Asociar un track a un álbum. |
| **Integración** | Negativas | Pruebas de reconocimiento: Monkeys y Rippers |Identificar errores en las 8 funcionalidades desarrolladas en la aplicación|
| **Sistema** | Funcional | Pruebas manuales  | Identificar errores en la funcionalidad de Consultar la información detallada de un artista |
| **Sistema** | Funcional | Pruebas manuales  | Identificar errores en la funcionalidad de Consultar la información detallada de un coleccionista |
| **Sistema** | Funcional | Pruebas manuales  | Identificar errores en la funcionalidad de Asociar un track a un álbum |
| **Sistem**| No Funcional | Pruebas automatizadas: Test de accesibilidad | Identificar problemas de accesibilidad relacionados con textos, colores, imágenes y descripciones. |
| **Sistem**| No Funcional | Pruebas manuales: Talkback | Identificar problemas de accesibilidad relacionados con textos, colores, imágenes y descripciones. |
  
## 2.5. Distribución de esfuerzo

Debido a la alta capacidad de desarrollo disponible en el equipo, se optará por una estrategia de pruebas piramidal, donde se les dará prioridad a las pruebas unitarias sobre las pruebas automatizadas y finalmente las manuales. Estas dos últimas se emplearán principalmente para asegurar la calidad y la fiabilidad en las diferentes versiones de Android.

Al contar con cuatro ingenieros, se espera tener una buena base de pruebas para validar la calidad de la plataforma. La descripción del esfuerzo a lo largo de las iteraciones se puede ver a continuación.

### Sprint 1
 | **Ingenieros** | --|
| --- | --- |
| **Día 1 – 30 de octubre** | **1 hora por ingeniero** - Creación de pruebas unitarias de la funcionalidad que cada ingeniero desarrolló.|
| **Día 2 – 31 de octubre** | **1 hora por ingeniero** - Continuación de creación de pruebas unitarias |
| **Día 3 – 1 de noviembre** | **1 hora por ingeniero** - Creación de pruebas E2E utilizando Compose Test para verificar las funcionalidades  |
| **Día 4 – 2 de noviembre** | **1 hora por ingeniero** - Ejecución de pruebas E2E creadas en Compose Test en las diferentes versiones de Android.|
| **Día 5 – 3 de noviembre** | **1 hora por ingeniero** - Pruebas manuales sobre las funcionalidades implementadas en la primera iteración. |

### Sprint 2
 | **Ingenieros** | --|
| --- | --- |
| **Día 1 – 13 de noviembre** | **1 hora por ingeniero** - Creación de pruebas unitarias de la funcionalidad que cada ingeniero desarrolló.|
| **Día 2 – 14 de noviembre** | **1 hora por ingeniero** - Creación de pruebas E2E utilizando Compose Test para verificar las funcionalidades |
| **Día 3 – 15 de noviembre** | **1 hora por ingeniero** - Continuar la creación de pruebas E2E utilizando Compose Test y ejecutar las pruebas  |
| **Día 4 – 16 de noviembre** | **1 hora por ingeniero** - Continuar la ejecución de pruebas E2E creadas en Compose Test en las diferentes versiones de Android.|
| **Día 5 – 17 de noviembre** | **1 hora por ingeniero** - Pruebas manuales sobre las funcionalidades implementadas en la segunda iteración en conjunto con la primera iteración. |

NOTA: Los recursos computacionales se utilizarán en la misma medida que se ejecuten las pruebas. Para la iteración 1 y 2 no se contemplará el uso de pruebas automáticas.

### Sprint 3
 | **Ingenieros** | --|
| --- | --- |
| **Día 1 – 27 de noviembre** | **1 hora por ingeniero** - Creación de pruebas unitarias de la funcionalidad que cada ingeniero desarrolló.|
| **Día 2 – 28 de noviembre** | **1 hora por ingeniero** - Creación de pruebas E2E utilizando Compose Test para verificar las funcionalidades |
| **Día 3 – 29 de noviembre** | **1 hora por ingeniero** -  Preparación de pruebas con Monkeys y Rippers sobre las 8 funcionalidades |
| **Día 4 – 30 de noviembre** | **1 hora por ingeniero** -  Ejecución de pruebas Monkeys y Rippers |
| **Día 5 – 1 de diciembre** | **1 hora por ingeniero 1 y 2** - Pruebas manuales sobre las 8 funcionalidades implementadas y de accesibilidad. **1 hora por ingeniero 3 y 4** - Ejecución y análisis de pruebas Monkeys y Rippers |


| **Recursos computacionales** | --|
|--|--|
| **Día 4 – 30 de noviembre** | **4 horas por máquina** -  Ejecución de pruebas Monkeys y Rippers |
| **Día 5 – 1 de diciembre** | **2 horas por máquina** - Ejecución y de pruebas Monkeys y Rippers |


# 3. Análisis del desempeño

Disponible en el perfilamiento: [Perfilamiento SP3](https://github.com/sebsulloa/vinilos-4203-2023-15/wiki/Perfilamiento_SP03)