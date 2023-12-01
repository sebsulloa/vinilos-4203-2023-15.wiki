**Corutinas en el código**

Esencialmente, hicimos uso de las corutinas en los llamados al backend a través de la API tal y como se realizó en el Sprint 2. Estas implementaciones se ven reflejadas particularmente en dos lugares.

_**Las siguientes prácticas fueron utilizadas para evitar ANRs en la aplicación.**_

1. Servicios: Uso de retrofit, sandwich y suspend

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/ec9d5bb5-f117-4ff9-8a6b-734e6460f60f)

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/2028ef50-a0ed-4e88-b8bd-8caf1fdf1431)

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/001d5ead-183e-4b84-a132-cde359867196)


2. Viewmodel: Implementación asíncrona del consumo de la respuesta de la API

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/9ce36032-4d50-4896-bfee-0d6d1ce5bed1)

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/b94f0dfd-a2c4-4623-a3fa-890a55787df3)
