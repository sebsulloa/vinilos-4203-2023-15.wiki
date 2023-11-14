# Estrategia de pruebas

1.
# Aplicación Bajo Pruebas

  1. **Nombre de la aplicación:** Vinilos
  2. **Versión:** 1.0
  3. **Descripción:** Vinilos es una aplicación móvil que brinda a sus usuarios información musical. Principalmente muestra información sobre álbumes de música, canciones, artistas y coleccionistas de canciones.
  4. **Funcionalidades Core**

- Ver listado de álbumes
- Ver listado de artistas

  1. **Diagrama de clases**

![](RackMultipart20231114-1-rzguyb_html_f115345c894f5e26.png)

  1. **Diagrama de componentes**

![](RackMultipart20231114-1-rzguyb_html_fd8776c85ee84d4f.png)

  1. **Diagrama de despliegue**

![](RackMultipart20231114-1-rzguyb_html_7376c3a4acaf3ac3.png)

1.
# Contexto de la estrategia de pruebas

  1.
## Objetivos

- Identificar errores en la funcionalidad de listar álbumes.
- Identificar errores en la funcionalidad de listar artistas.
- Implementar pruebas unitarias para el listado de álbumes y artistas que cubran al menos el 40% del código correspondiente, con el fin de mejorar la calidad y la fiabilidad de la APP.

  1.
## Duración de la iteración de pruebas

Para la primera iteración de pruebas se contará con 4 horas diarias entre los días 30 de octubre y 3 de noviembre.

  1.
## Presupuesto para pruebas

    1.
### Recursos Humanos

Durante el periodo de pruebas se contará con 4 ingenieros profesionales con un tiempo disponible de 4 horas/persona. Cada ingeniero cuenta con experiencia en desarrollo de software y ejecución de pruebas manuales y automatizadas a partir de lo visto en el curso de pruebas automatizadas.

    1.
### Recursos Computacionales

Cada ingeniero cuenta con su computadora y móvil personal, a su vez también se cuenta alternativamente con emuladores móviles otorgados por Android en caso de ser requerido.

Para el periodo de pruebas se obtiene un cálculo total de 4 horas/máquina/día, cada máquina cuenta con especificaciones similares a las siguientes, las cuales brindan el rendimiento suficiente para correr las pruebas en una instancia local de aplicación.

En la siguiente tabla se encuentra la especificación de los recursos computacionales:

| **Computadoras personales** | **Dispositivos móviles** |
 |
| --- | --- | --- |
|
 ![](RackMultipart20231114-1-rzguyb_html_a1fe8ea2c6598e5e.png) | ![](RackMultipart20231114-1-rzguyb_html_4b5f57088c56e5fa.png) |
 |

En cuando a la especificación de los emuladores Android, se utilizarán en versión de Android igual o mayor a 8.0 (Oreo) y Pixel igual o mayor a 2 (Oreo).

  1.
## TNT (Técnicas, Niveles y Tipos) de pruebas

| Nivel  | **Tipo ** | **Técnica ** | **Objetivo ** |
| --- | --- | --- | --- |
| **Unidad ** | Funcional  | Pruebas unitarias (Instrumentales) | Implementar pruebas unitarias para el listado de álbumes y artistas que cubran al menos el 40% del código correspondiente, con el fin de mejorar la calidad y la fiabilidad de la APP. |
| **Integración ** | Funcional  | Pruebas E2E,API de automatización: Compose Test  | Identificar errores en la funcionalidad de listar álbumes |
| **Integración ** | Funcional  | Pruebas E2E,API de automatización: Compose Test | Identificar errores en la funcionalidad de listar artistas |
| **Sistema ** | Funcional | Pruebas manuales  | Identificar errores en la funcionalidad de listar álbumes |
| **Sistema** | Funcional | Pruebas manuales  | Identificar errores en la funcionalidad de listar artistas |

  1.
## Distribución de esfuerzo

Debido a la alta capacidad de desarrollo disponible en el equipo, se optará por una estrategia de pruebas piramidal, donde se les dará prioridad a las pruebas unitarias sobre las pruebas automatizadas y finalmente las manuales. Estas dos últimas se emplearán principalmente para asegurar la calidad y la fiabilidad en las diferentes versiones de Android.

Al contar con cuatro ingenieros, se espera tener una buena base de pruebas para validar la calidad de la plataforma. La descripción del esfuerzo a lo largo de la primera iteración se puede ver a continuación.

|
 | **Ingenieros** |
| --- | --- |
| **Día 1 – 30 de octubre** | **1 hora por ingeniero**
- Creación de pruebas unitarias de la funcionalidad que cada ingeniero desarrolló.
 |
| **Día 2 – 31 de octubre** | **1 hora por ingeniero**
- Continuación de creación de pruebas unitarias
 |
| **Día 3 – 1 de noviembre** | **1 hora por ingeniero**
- Creación de pruebas E2E utilizando Compose Test para verificar las funcionalidades
 |
| **Día 4 – 2 de noviembre** | **1 hora por ingeniero**
- Ejecución de pruebas E2E creadas en Compose Test en las diferentes versiones de Android.
 |
| **Día 5 – 3 de noviembre** | **1 hora por ingeniero**
- Pruebas manuales sobre las funcionalidades implementadas en la primera iteración.
 |

Los recursos computacionales se utilizarán en la misma medida que se ejecuten las pruebas. Para esta primera iteración no se contemplará el uso de pruebas automáticas.