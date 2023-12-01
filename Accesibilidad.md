**Conclusiones**

* En general la [prueba de accesibilidad](https://github.com/sebsulloa/vinilos-4203-2023-15/wiki/Test_Accesibilidad) no generó problemas críticos. Por la parte de colores, no se generó ningún problema de contrastes que pudieran dificultar la visualización de componentes. 
* El Test de Accesibilidad generó una sugerencia relacionada con textos repetidos a lo largo de la aplicación. Esto se debe a los datos de prueba que estamos utilizando (los listados contienen casi los mismos items), y a que los títulos de cada página están duplicados con los botones de navegación.
* Se actualizaron los componentes a los que le hacía falta "ContenteDescription", pero sin saber que esto beneficiaría la accesibilidad, en entregas anteriores ya lo habíamos realizado para la mayoría de ellos.
* Android Lint no hace mayor referencia a componentes creados a través de Compose.

**Evidencia uso de accesibilidad**

Pull request de accesibilidad: https://github.com/sebsulloa/vinilos-4203-2023-15/pull/58

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/85d32572-d1ea-4673-8a67-06650be50123)

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/8771f831-c4ac-4f3b-a776-c9715134da0e)

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/d7e6d145-36c0-45f1-967e-63ad54a10534)

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/6316ea1d-579c-4601-8576-abb673d37118)

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/cfe429e0-4da2-4721-864b-ed476bfaf8ef)

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/0e0c5e7c-70c3-4dd0-a94a-67bc65529a1d)

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/c29b435a-a480-4172-8f22-40ee0adbdff6)

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/123520441/1ac5d064-ef55-47a2-a829-ea76c3221e5e)
