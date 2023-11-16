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

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/559565d4-fb76-402d-819c-1532abe16dff)

**Dispositivo 2**

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/cd8d0f63-aadf-43cf-881e-74872c82b811)


**Dispositivo 3**

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/f0f5e568-6e1e-4395-9453-daf82e607699)


**Conclusiones**

Durante el perfilamiento de la aplicación pudimos observar el consumo de CPU, memoria y batería. A pesar de ser una aplicación pequeña podemos resaltar el uso mínimo de CPU y de batería durante la ejecución de las funcionalidades básicas. 
Por una parte, la CPU sólo se incrementa en el momento en el que se refrescan los datos de cada uno de los listados. Esto se ve particularmente reflejado cuando se ingresa a una nueva página o cuando se hace scroll-down en cualquiera de los listados.

Por otro lado, el uso de memoria incrementa a medida que se ingresan a nuevos listados ya que los datos son almacenados en memoria. Esto puede mejorar en el futuro con la implementación de paginación en el backend, con el objetivo de sólo pedir los datos iniciales de cada lista. Luego, cuando se empieza el desplazamiento sobre cada listado es cuando se pueden ir obteniendo los siguientes datos. 
