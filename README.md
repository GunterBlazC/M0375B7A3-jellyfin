# M0375B7A3-jellyfin
## Parte teorica
### Que es Jellyfin?
Jellyfin es un servidor multimedia de código abierto que permite organizar, gestionar y reproducir contenido como películas, series, música o fotos desde distintos dispositivos dentro de una red.

Su principal ventaja es que es completamente gratuito y no depende de servicios externos, por lo que el usuario tiene el control total de sus datos y de su contenido multimedia.

Jellyfin funciona como un “Netflix personal”, ya que permite crear bibliotecas, añadir contenido propio y acceder a él desde el navegador, el móvil o incluso una Smart TV.

Además, es compatible con múltiples formatos de vídeo y audio y permite la transcodificación, lo que hace posible reproducir contenido en distintos dispositivos sin problemas de compatibilidad.

### Comparativa Jellyfin vs Plex
Jellyfin y Plex son dos servidores multimedia muy similares, pero con algunas diferencias importantes.

Por un lado, Jellyfin es completamente gratuito y de código abierto, lo que significa que no tiene funciones de pago ni limitaciones ocultas. En cambio, Plex funciona con un modelo freemium, donde algunas funciones avanzadas requieren una suscripción de pago.

Otra diferencia importante es la privacidad. Jellyfin no depende de servidores externos, mientras que Plex sí utiliza servicios en la nube, lo que implica que parte de la información pasa por sus servidores.

En cuanto a facilidad de uso, Plex suele ser más sencillo de configurar al principio, ya que está más orientado a usuarios sin experiencia. Sin embargo, Jellyfin ofrece mayor control y personalización, aunque puede requerir más configuración inicial.

En resumen, Jellyfin es mejor opción si se busca control total y software libre, mientras que Plex puede ser más cómodo para usuarios que quieren algo rápido y fácil de usar.

## Parte practica 

Primero preparé la máquina virtual con Ubuntu en VirtualBox e instalé Docker para poder trabajar con Jellyfin dentro de un contenedor. Cuando terminó la instalación, hice una comprobación para asegurarme de que Docker estaba funcionando correctamente.

<img src="https://github.com/user-attachments/assets/201e4309-73cd-44ef-b47f-e827725c3d0d" />

Después instalé todos los paquetes necesarios y dejé Docker completamente listo para poder ejecutar contenedores sin problemas.

<img src="https://github.com/user-attachments/assets/9a5737ab-cd49-413b-bf26-19a9fe28238a" />

Una vez instalado, comprobé el estado del servicio Docker para asegurarme de que estaba activo y funcionando correctamente en el sistema.

<img src="https://github.com/user-attachments/assets/a95173ab-4e37-46b8-bd66-02a0651fd5b8" />

Para facilitar el uso de Docker, añadí mi usuario al grupo correspondiente para poder ejecutar comandos sin necesidad de usar sudo constantemente.

<img src="https://github.com/user-attachments/assets/749d6f96-e252-4888-a3ca-0256b30892eb" />

Después lancé el contenedor de Jellyfin utilizando Docker, configurando el puerto 8096 y los volúmenes necesarios para enlazar las carpetas del sistema con el contenedor.

<img src="https://github.com/user-attachments/assets/6d050115-d06b-41b7-baa2-d298fa271dd1" />

Una vez iniciado el contenedor, accedí a Jellyfin desde el navegador usando la IP de la máquina virtual y el puerto configurado. Al entrar apareció el asistente de configuración inicial.

<img src="https://github.com/user-attachments/assets/ac03dc98-ec65-4c91-a7db-e2251a35c3b7" />

En este asistente configuré el nombre del servidor y el idioma, dejando preparado el entorno básico para continuar con la instalación.

<img src="https://github.com/user-attachments/assets/6d589779-517a-4beb-acc1-8ee9eee75f97" />

A continuación avancé hasta la sección donde se crean las bibliotecas multimedia, que es donde se define el contenido que va a gestionar Jellyfin.

<img src="https://github.com/user-attachments/assets/962847fa-b9b2-4c20-85bc-f5c19c288ef4" />

Después creé una biblioteca de tipo música y configuré la ruta /media, que estaba enlazada mediante Docker con la carpeta ~/jellyfin/media del sistema.

<img src="https://github.com/user-attachments/assets/1b16d0bd-b6df-4f42-9570-b31adb1527d8" />

Una vez creada la biblioteca, copié un archivo de audio a la carpeta correspondiente para que el servidor pudiera detectarlo correctamente.

<img src="https://github.com/user-attachments/assets/4623028c-6f61-4f19-82ca-af7443f4a58e" />

Después inicié sesión en Jellyfin y accedí al panel principal, donde ya se podía ver la biblioteca creada y el contenido añadido.

<img src="https://github.com/user-attachments/assets/3568faf3-6da3-4e88-bae7-8a5397689d38" />

A continuación comprobé que el archivo de audio se reproducía correctamente desde la interfaz web, confirmando que todo funcionaba bien en el servidor.

<img src="https://github.com/user-attachments/assets/a35e23f2-78e9-4520-a3b2-d10273f37936" width="300" />

Después instalé la aplicación de Jellyfin en el móvil e intenté conectarme al servidor usando la IP de la máquina virtual y el puerto 8096. En el primer intento me dio error porque el móvil no estaba en la misma red.

<img src="https://github.com/user-attachments/assets/acb832ab-e513-4d85-be20-f21c43caac0b" width="300" />

Una vez corregido ese problema y conectados ambos dispositivos a la misma red WiFi, la aplicación ya pudo encontrar el servidor y permitir el inicio de sesión.

<img src="https://github.com/user-attachments/assets/4531cc75-d0ce-45da-bec4-da0ce4b7bb26" width="300" />

Finalmente comprobé que desde el móvil también se mostraba la biblioteca de música y el archivo añadido, confirmando que Jellyfin funcionaba correctamente tanto desde el navegador como desde otros dispositivos.

### Errores y soluciones
Problemas encontrados

Durante la práctica me encontré con varios problemas que tuve que ir solucionando:

Error al acceder desde el móvil
Al intentar conectarme desde el móvil no podía acceder al servidor.
✔️ Solución: conectar el móvil y la máquina virtual a la misma red WiFi.

Problemas con el usuario y contraseña
No recordaba el usuario creado en Jellyfin y no podía iniciar sesión.
✔️ Solución: volver a configurar correctamente el usuario o reiniciar el contenedor.

La biblioteca aparecía vacía
Jellyfin no mostraba ningún archivo aunque la biblioteca estaba creada.
✔️ Solución: copiar archivos dentro de la carpeta ~/jellyfin/media para que el servidor los detecte.

No funcionaba arrastrar archivos
No podía mover archivos fácilmente desde el explorador.
✔️ Solución: usar comandos en terminal como cp o mv.

### Conclusiones
En esta práctica he aprendido a instalar y configurar un servidor multimedia usando Docker, así como a trabajar con contenedores de forma práctica.

También he entendido cómo funciona Jellyfin y cómo se pueden crear bibliotecas multimedia y acceder a ellas desde distintos dispositivos.

Uno de los puntos más importantes ha sido comprobar que la red influye directamente en el acceso al servicio, especialmente al conectarse desde el móvil.

En general, la práctica me ha servido para entender mejor el uso de Docker en entornos reales y cómo montar servicios útiles dentro de una red local.

### Webgrafía

- https://jellyfin.org/docs/

- [https://punkymo.gitbook.io/miwiki](https://punkymo.gitbook.io/miwiki)

- https://hub.docker.com/r/jellyfin/jellyfin

- https://www.plex.tv/
