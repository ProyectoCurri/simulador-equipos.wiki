# Descripción del problema

A diferencia de otros motores como Unity, Unreal Engine almacena mapas, assets y blueprints como archivos binarios. 

Esto hace que el desarrollo basado en branches y merges sea inviable, a no ser que queramos modificar todos los cambios a mano, ya que no tendremos forma de resolver los conflictos. 

Solamente podremos hacerlo cuando se trate de archivos de código C++.

A pesar de esto, se pueden realizar comparaciones entre diferentes versiones de Assets y Blueprints dentro del propio entorno de desarrollo tal y como se describe en [Diffing Unreal Assets](https://www.unrealengine.com/en-US/blog/diffing-unreal-assets). La comparación entre Blueprints se realiza de forma nativa, mientras que la comparación de Assets se puede realizar con una herramienta externa como por ejemplo [KDiff3](https://kdiff3.sourceforge.net/).

# Opciones disponibles

## Desarrollo síncrono en la misma red local

Desde la versión 4.22, Unreal Engine introdujo la posibilidad de que varios editores conectados en red local puedan trabajar a la vez en tiempo real en el mismo archivo. Cualquier mínimo cambio realizado en uno de los editores conectados, se verá reflejado en el resto de forma casi inmediata.

Si se trabaja en un aula al mismo tiempo en el proyecto, puede ser la opción ideal. Además, solamente uno de los desarrolladores tendría que hacer el commit, facilitando el flujo de trabajo.

Para configurarlo, hay que seguir las intrucciones de la [documentación](https://docs.unrealengine.com/4.27/en-US/ProductionPipelines/MultiUserEditing/QuickStart/).

## Desarrollo síncrono en diferentes redes (remoto)

Debido a las limitaciones de sistemas de control de versiones como Git a la hora de ver los cambios en archivos binarios, no se recomienda el trabajo síncrono desde ubicaciones diferentes.

No obstante, hay un par de cosas que pueden probarse (aunque ninguna es simple):

- Configurar el Multi-User Editing del apartado anterior, conectando todos los equipos que trabajen de forma síncrona a través de una VPN (y simulando, por lo tanto, que están en la misma red local).
- Utilizar la herramienta [Gitalong](https://github.com/douglaslassance/gitalong). Si todos los desarrolladores la instalan y configuran, te notifica si algún otro/a desarrollador/a está modificando el mismo archivo que tú (aunque no haya hecho commit), advirtiéndote de que puede producirse un conflicto (se producirá seguro en archivos binarios). No es recomendable porque está en fase beta y parece que se ha abandonado su desarrollo.

## Consejos

- Una sola rama para el arte (creación de assets).
- Hacer push de forma frecuente de los cambios.
- Realizar los commits haciendo descripciones detalladas de los cambios realizados.

# Marco de trabajo propuesto

## Distribución de ramas

- **main**: Rama en la que hacer merge una vez que el desarrollo haya pasado por la rama testing.
- **testing**: Rama en la que no se añaden nuevas funcionalidades, sino que solamente se corrigen errores. Si no hay errores y se hace una build correcta, hacer merge en la rama Main.
- **Develop**: Rama en la que se hace merge de las ramas de los diferentes equipos de desarrollo o arte. Si se unen varias sin conflicto, hacer merge a Testing.
- **art**: Rama única para trabajar en la creación de assets. Una vez un asset nuevo esté finalizado, hacer merge con Develop.
- **develop-alberti**: Rama de desarrollo para las tareas asignadas al alumnado del IES Rafael Alberti. Si están trabajando en diferentes tareas al mismo tiempo, pueden crearse varias ramas (Develop Alberti 2, Develop Alberti 3...), pero no es recomendable. Una vez se ha añadido una funcionalidad nueva mínima, hacer merge con Develop para evitar conflictos con otras.
- **develop-clara**: Rama de desarrollo para las tareas asignadas al alumnado del IES Clara del Rey. Si están trabajando en diferentes tareas al mismo tiempo, pueden crearse varias ramas (Develop Clara 2, Develop Clara 3...), pero no es recomendable. Una vez se ha añadido una funcionalidad nueva mínima, hacer merge con Develop para evitar conflictos con otras.

## Directrices

- Si un/a alumno/a está trabajando en una rama debe hacer push constantemente y sincronizar los nuevos cambios en la rama Develop.
- Todos los commits deben ser muy descriptivos, indicando en el cuerpo del mismo cuáles son los cambios exactos realizados.
- Utilizar el plugin de [Source Control en Unreal](https://docs.unrealengine.com/4.27/en-US/Basics/SourceControl/). Ayuda a resolver connflictos entre Blueprints, permitiendo consultar los cambios de forma visual.
- Si se está trabajando de forma síncrona en el mismo centro (y, por lo tanto, en la misma red), usar [Multi-User Editing](https://docs.unrealengine.com/4.27/en-US/ProductionPipelines/MultiUserEditing/QuickStart/) de Unreal.
- Evitar trabajar de forma síncrona en diferentes centros (que se estén encargando del desarrollo, tareas de arte y desarrollo sí pueden hacerse al mismo tiempo).
- Todos los commits se reportarán a un canal en el Discord, para que cualquier persona que esté trabajando sea notificada y pueda sincronizar los cambios.

# Fuentes de información

- [GIT Basics for Unreal Engine Developers](https://www.linkedin.com/pulse/git-basics-unreal-engine-developers-mika-laaksonen)
- [Source Control en Unreal](https://docs.unrealengine.com/4.27/en-US/Basics/SourceControl/)
- [Getting Started with Multi-User Editing](https://docs.unrealengine.com/4.27/en-US/ProductionPipelines/MultiUserEditing/QuickStart/)
- [Avoiding binary conflicts when using Git](https://medium.com/@douglaslassance/avoiding-binary-conflicts-when-using-git-3f220dfa6487)
- [Git with Unreal Engine 5](https://www.anchorpoint.app/blog/git-with-unreal-engine-5)
- [KDiff3](https://kdiff3.sourceforge.net/)