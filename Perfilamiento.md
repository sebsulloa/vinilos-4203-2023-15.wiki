# **Etapas perfilamiento**

Para el perfilamiento de la aplicación Vinilos se realizarán los siguientes pasos en 3 dispositivos diferentes, con el objetivo de analizar el consumo de memoria, CPU, batería y estado de red durante la ejecución de las diferentes funcionalidades.

1. Desinstalar la aplicación en caso de que ya exista una versión instalada.
2. Ejecución de la aplicación.
3. Por defecto, la aplicación carga el listado de álbumes en la pantalla principal. Este listado es obtenido por medio del endpoint disponible en el backend. 
4. Realizar el gesto de "swipe-down" en la pantalla de álbumes. En esta ocasión el Repository se encargará de refrescar los datos de los álbumes desde la base de datos local.
5. Desplazarse a lo largo de la lista de álbumes para revisar cómo se renderiza cada uno de los items de manera optimizada.
6. Ingresar al detalle de un álbum aleatorio.
7. Ingresar al listado de artistas.
8. Ingresar al listado de coleccionistas.

Para los pasos 3, 5 y 6 se hará una revisión sobre el consumo de memoria, CPU y consumo de red en este punto. Particularmente porque es necesario acceder a recursos externos de la aplicación.

# **Perfilamiento, resultados y conclusiones**

**Dispositivo 1**

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/37bfc39d-9338-4b49-927e-527ed96d3bfc)

**Dispositivo 2**



**Dispositivo 3**

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/f0f5e568-6e1e-4395-9453-daf82e607699)
