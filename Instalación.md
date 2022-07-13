## Instalación del ambiente de Desarrollo

### Windows

1. Asegúrate de descargar la versión más reciente de Android Studio en el siguiente link: https://developer.android.com/studio?hl=es-419
![image](https://user-images.githubusercontent.com/79923249/178640613-5c48d2a1-9813-4200-9b76-c651a128eda3.png)

2. Haz doble click en el archivo .exe para instalarlo.

3. Sigue los pasos del asistente de configuración en Android Studio y asegúrate de instalar los paquetes de SDK que recomiende.
![image](https://user-images.githubusercontent.com/79923249/178641466-2f1d0b0d-448d-4654-945a-e6b373dbd1b8.png)

### Mac 

1. Ejecuta el archivo DMG de Android Studio.

2. Arrastra y suelta Android Studio en la carpeta Aplicaciones y, luego, inícialo.
![image](https://user-images.githubusercontent.com/79923249/178641575-83fa1f36-c582-4037-abec-65bce1c3b72d.png)

3. Elige si deseas importar configuraciones anteriores de Android Studio y, luego, haz clic en OK.
![image](https://user-images.githubusercontent.com/79923249/178641645-9092b103-9cd4-4864-aece-318a27e188cd.png)

4. El asistente de configuración de Android Studio te guiará por el resto de la configuración, lo que incluye la descarga de los componentes del SDK de Android que se necesiten para el desarrollo.

## Pruebas Manuales

### Instalación del Emulador

1.  Deberás crear un AVD que modele cada dispositivo en el que se ejecutará la app según su diseño.

2.  En la pantalla de bienvenida de Android Studio, selecciona More Actions > Virtual Device Manager.
![image](https://user-images.githubusercontent.com/79923249/178646161-b96c462a-e052-4fbe-a278-d0ae3218b3a7.png)

3. Después de abrir un proyecto, selecciona View > Tool Windows > Device Manager en la barra de menú principal.
![image](https://user-images.githubusercontent.com/79923249/178646208-b32343c0-d2f6-493b-9c9b-ae461f27100d.png)

### Ejecución del Emulador

1. En la barra de herramientas, selecciona el AVD en el que deseas ejecutar la app desde el menú desplegable del dispositivo de destino.
2. Haz clic en Run. Si recibes un mensaje de error o de advertencia en la parte superior del diálogo, haz clic en el vínculo para obtener más información o corregir el problema.
Debes corregir algunos errores para poder continuar, como ciertos problemas del Hardware Accelerated Execution Manager (HAXM de Intel).

### Implemetación en Producción

1. Para correr desde Heroku deberás instalar el Add-on Postgress.
![image](https://user-images.githubusercontent.com/79923249/178648247-b4b7e63e-56cc-4710-b978-7932eaaa6576.png)

2. Y conectarla a la base de datos por medio del código que aparece en la documentación
![image](https://user-images.githubusercontent.com/79923249/178648375-3f7f3d5c-ee4a-4a48-bb6f-d7ff5a6d285b.png)

