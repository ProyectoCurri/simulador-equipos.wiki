# Compilar y desplegar UE 4.27 + Quest2

![Disclaimer: WOMM, YMMV](./img/679192-3181341497.png)

## Referencias

- [Creating Your First Meta Quest VR App in Unreal Engine](https://developer.oculus.com/documentation/unreal/unreal-quick-start-guide-quest/)
- [Oculus Quest: Compile and Package Apps with Unreal Engine](https://developer.oculus.com/documentation/unreal/unreal-ide-guide-android/)
- [My UE4.27 Project Settings To Build Oculus / Meta Quest 2 Applications And Performance Settings ](https://www.youtube.com/watch?v=y3xFZF9Nyt4)

## Herramientas

- UE 4.27
- Descargar con Android SDK Manager en Android Studio
  - Android SDK Platform 29 (Android 10.0 Q)
  - Android SDK Build-tools 29.0.2 (aunque en realidad usa la versión más alta que haya instalada en el sistema y no he encontrado cómo modificar esto) 🚨Ojo con utilizar versiones más recientes, en especial a partir de la 30, porque se ha eliminado la herramienta DX que es utilizada por AutomationTool.
  - Android NDK 23.0.7599858
- Java (para Gradle) en mi caso jdk-11.0.18+10 Temurin desde [Adoptium.net](https://adoptium.net/temurin/releases/) 🚨 Ojo con utilizar versiones recientes del JDK o dará errores de construcción.
- [Meta Quest Developer Hub](https://developer.oculus.com/documentation/unreal/ts-odh/)

## Configuración

1. Sigue los pasos de [Configure the Project for Meta Quest Development](https://developer.oculus.com/documentation/unreal/unreal-quick-start-guide-quest/#configure)
1. Adicionalmente
   - En Android > Build
     - Desmarcar soporte armv7
     - Marcar soporte arm64

## Empaquetar

Hacer el build mediante `Archivo > Empaquetar el proyecto > Android > Android (Multi: ASTC,DXT,ETC2)` en lugar de desde `Lanzar` para asegurarnos de que se crea un APK correctamente, a veces se despliega bien en las gafas mediante `Launch` pero luego falla al empaquetar.

## Desplegar

Utiliza la aplicación Meta Quest Developer Hub para subir al visor el APK recién empaquetado.
