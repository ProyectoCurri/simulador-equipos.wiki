# Compilar y desplegar UE 4.27.2 + Quest2

![Disclaimer: WOMM, YMMV](./img/679192-3181341497.png)

Existen dos posibilidades para desarrollar aplicaciones de realidad virtual para Meta Quest con Unreal Engine 4.27.2.

- Utilizar la versión oficial de Unreal Engine 4.27.2 y el plugin Oculus OpenXR (versión beta)
- Utilizar el _fork_ de Unreal Engine 4.27.2 mantenido por Meta y el plugin Oculus VR.

A continuación se detallan los pasos para configurar el entorno de desarrollo en ambos casos.

## _Fork_ de Unreal Engine de Meta

🚨 Este _fork_ solo funciona en Windows, no en Mac ni en Linux.

### Compilar Unreal Engine

1. Instalar Visual Studio 2022 Community Edition con la carga de trabajo de Desarrollo de juegos con C++.
1. Descargar el _fork_ de Unreal Engine de Meta. En este ejemplo se usa la release [UnrealEngine-oculus-4.27.2-release-1.81.0-v49.4](https://github.com/Oculus-VR/UnrealEngine/releases/tag/oculus-4.27.2-release-1.81.0-v49.3)
1. Descomprimir el fork en una carpeta con nombre corto desde la raíz, por ejemplo, `C:/UE4`.
1. Dentro de la carpeta, ejecutar el script `Setup.bat` para descargar las dependencias. Este proceso lleva mucho tiempo.
1. Seguidamente, ejecutar el script `GenerateProjectFiles.bat` para generar la solución y proyectos de Visual Studio.
1. Abrir el fichero de solución `UE4.sln` con Visual Studio 2022, seleccionar la configuración `Development Editor` y la plataforma `Win64`. Hacer clic derecho en el proyecto UE4 y compilar. Este proceso lleva mucho tiempo.
1. Una vez compilado, el ejecutable está en el subdirectorio `\Engine\Binaries\Win64`

🚨 Tras compilar el proyecto UE4, es recomendable compilar los proyectos UnrealLightMass y AutomationTool

Ahora puedes ejecutar Unreal Engine 4.27.2 y compilar tu aplicación

### Dependencias

Es necesario descargar e instalar correctamente las dependencias de Android para compilar para las Quest 2. Para la versión de Unreal Engine que se ha utilizado, las dependencias son:

- Android platform 28
- NDK 21
- Android command line tools 8
- Android SDK buidltools 28.0.3
- Java (para Gradle) en mi caso jdk-11.0.18+10 Temurin desde [Adoptium.net](https://adoptium.net/temurin/releases/) 🚨 Ojo con utilizar versiones recientes del JDK o dará errores de construcción.

Puedes instalarlas con el SDK Manager de Android Studio o mediante el script ` Engine/Extras/Android/SetupAndroid.bat`. Si usas ese script, debes sustituir **todas** las asignaciones de la variable `SDKMANAGER` a `set SDKMANAGER=%STUDIO_SDK_PATH%\cmdline-tools\8.0\bin\sdkmanager.bat`. Este archivo se puede utilizar como referencia para identificar las dependencias a instalar con el SDK Manager de Android Studio.

🚨 Asegúrate de que tienes exclusivamente esas dependencias instaladas, ni versiones superiores ni inferiores.

### Configuración

1. Sigue los pasos de [Configure the Project for Meta Quest Development](https://developer.oculus.com/documentation/unreal/unreal-quick-start-guide-quest/#configure)
1. Configura las rutas al SDK y el NDK 21. Selecciona NDK API Level `android-21` y SDK API Level `matchndk`
1. Adicionalmente
   - En Android > Build
     - Desmarcar soporte armv7
     - Marcar soporte arm64
1. Utiliza el plugin Oculus VR

## Versión oficial de Unreal Engine

### Dependencias

- UE 4.27.2
- Descargar con Android SDK Manager en Android Studio
  - Android SDK Platform 29 (Android 10.0 Q)
  - Android SDK Build-tools 29.0.3 (aunque en realidad usa la versión más alta que haya instalada en el sistema y no he encontrado cómo modificar esto)
  - Android NDK 23.0.7599858
- Java (para Gradle) en mi caso jdk-11.0.18+10 Temurin desde [Adoptium.net](https://adoptium.net/temurin/releases/) 🚨 Ojo con utilizar versiones recientes del JDK o dará errores de construcción.
- [Meta Quest Developer Hub](https://developer.oculus.com/documentation/unreal/ts-odh/)

### Configuración

1. Sigue los pasos de [Configure the Project for Meta Quest Development](https://developer.oculus.com/documentation/unreal/unreal-quick-start-guide-quest/#configure)
1. Adicionalmente
   - En Android > Build
     - Desmarcar soporte armv7
     - Marcar soporte arm64
1. Habilita el plugin Oculus OpenXR y deshabilita Oculus VR.

## Build

Hacer el build mediante `Archivo > Empaquetar el proyecto > Android > Android (ASTC)` en lugar de desde `Lanzar` para asegurarnos de que se crea un APK correctamente, a veces se despliega bien en las gafas mediante `Launch` pero luego falla al empaquetar. [ASTC](https://developer.android.com/guide/playcore/asset-delivery/texture-compression) es el formato de compresión de texturas.

## Referencias

- [Creating Your First Meta Quest VR App in Unreal Engine](https://developer.oculus.com/documentation/unreal/unreal-quick-start-guide-quest/)
- [Setting Up Android SDK and NDK for Unreal](https://docs.unrealengine.com/4.27/en-US/SharingAndReleasing/Mobile/Android/Setup/AndroidStudio/)
- [Oculus Quest: Compile and Package Apps with Unreal Engine](https://developer.oculus.com/documentation/unreal/unreal-ide-guide-android/)
- [My UE4.27 Project Settings To Build Oculus / Meta Quest 2 Applications And Performance Settings ](https://www.youtube.com/watch?v=y3xFZF9Nyt4)
