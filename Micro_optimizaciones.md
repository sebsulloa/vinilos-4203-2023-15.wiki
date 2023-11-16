## Micro-optimizaciones

En esta entrega nos enfocamos en realizar micro-optimizaciones relacionadas con el rendimiento (Performance), para esto nos apoyamos en la herramienta Android Lint. En la siguiente imagen se pueden observar el resultado al ejecutar el Code Scan.

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/124001251/7ce5220c-6b79-4616-96e7-cecb0b62a64d)

A continuación, se encuentra en detalle las mejoras que se realizaron.

### Recursos sin utilizar

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/124001251/fc8c8eae-3d1d-457f-afd6-65c6cfb7ca70)
![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/124001251/b2bf1777-3356-4cd1-b357-55e12559609a)

Se eliminaron los recursos en colors.xml que no se están utilizando. Esto es importante debido a que al cargar la aplicación estos se cargan a memoria de manera innecesaria.

### Remplazar Kapt usage con KSP

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/124001251/4a8c9cb2-5d1d-45d1-9fcb-4d41381455c2)

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/124001251/63b8f010-c76f-429b-9380-8c46b8e64ddb)


Se sustituyó Kapt por KSP, dado que KSP realiza el análisis directo del código Kotlin, logrando una velocidad hasta 2 veces superior. Además, tiene una mejor comprensión de las construcciones del lenguaje Kotlin.

 ## Acceso al estado puede causar que el valor sea "autoboxed"

![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/124001251/cfe184fa-1426-4eef-88fb-9e1434a43ca7)
![image](https://github.com/sebsulloa/vinilos-4203-2023-15/assets/124001251/3d891d5d-8a74-4a1c-bc56-be125caeccba)

Se realizo el cambio de value a long value para evitar alocación innecesaria.


Pull-Request con las modificaciones realizadas para estos cambios: https://github.com/sebsulloa/vinilos-4203-2023-15/pull/50
