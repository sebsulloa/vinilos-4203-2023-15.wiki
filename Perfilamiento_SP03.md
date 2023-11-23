# **Etapas perfilamiento**

Para el perfilamiento de la aplicación Vinilos se realizarán los siguientes pasos en 3 dispositivos diferentes, con el objetivo de analizar el consumo de memoria, CPU, batería y estado de red durante la ejecución de las diferentes funcionalidades.

1. Desinstalar la aplicación en caso de que ya exista una versión instalada.
2. Ejecución de la aplicación.
3. Por defecto, la aplicación carga el listado de álbumes en la pantalla principal. Este listado es obtenido por medio del endpoint disponible en el backend. 
4. Realizar el gesto de "swipe-down" en la pantalla de álbumes. En esta ocasión el Repository se encargará de refrescar los datos de los álbumes desde la base de datos local.
5. Desplazarse a lo largo de la lista de álbumes para revisar cómo se renderiza cada uno de los items de manera optimizada.
6. Ingresar al detalle de un álbum aleatorio.
7. Asignar un nuevo track al álbum seleccionado.
8. Ingresar al listado de artistas.
9. Ingresar al detalle de un artista aleatorio.
10. Ingresar al listado de coleccionistas.
11. Ingresar al detalle de un coleccionista.


# **Perfilamiento, resultados y conclusiones**

**Dispositivo 1**

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/5ae922e9-6c4b-4c51-ae0f-10c274b11ab7)


**Dispositivo 2**

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/124001251/0dd46ef0-1536-46ba-8117-631ba041f245)


**Dispositivo 3**



**Conclusiones**

Las pruebas de profiler y app inspection realizadas en Android Studio proporcionaron valiosa información sobre el rendimiento de la aplicación bajo diferentes escenarios. En general, la aplicación mostró un comportamiento eficiente en términos de uso de la CPU, con la notable excepción de los momentos en que se realizan desplazamientos sobre listados, lo que coincide con la descarga de diversas imágenes de Internet.

El análisis del rendimiento reveló que los picos de CPU están directamente relacionados con la carga de imágenes durante la navegación por listados. Este hallazgo sugiere que optimizar la descarga y el manejo de imágenes podría ser una área clave de mejora para reducir la carga en la CPU y mejorar la experiencia del usuario durante la navegación.

Además, se observó un uso eficiente de la librería Room para almacenar datos JSON en DAOs, permitiendo un acceso fluido a la información incluso en modo fuera de línea. Sin embargo, como práctica actual, se guardaron casi todos los listados del backend, lo que resultó en un crecimiento considerable en la base de datos local y un aumento en el consumo de memoria. Para futuras implementaciones, se recomienda una selección más cuidadosa de los datos a almacenar localmente, considerando únicamente aquellos necesarios para la experiencia del usuario y evitando un crecimiento innecesario de la base de datos y la utilización excesiva de memoria.

