Parte práctica

Primero preparé la máquina virtual en VirtualBox con Ubuntu e instalé Docker para poder trabajar con contenedores. Una vez instalado, comprobé que Docker funcionaba correctamente ejecutando un contenedor de prueba, lo que me confirmó que el entorno estaba listo para continuar.

<img src="https://github.com/user-attachments/assets/201e4309-73cd-44ef-b47f-e827725c3d0d" />

Después ejecuté el contenedor de Jellyfin usando el comando docker run, donde configuré el puerto 8096 y los volúmenes para enlazar las carpetas del sistema con el contenedor. Esto permitió que el servidor pudiera acceder a los archivos multimedia guardados en la máquina.

<img src="https://github.com/user-attachments/assets/9a5737ab-cd49-413b-bf26-19a9fe28238a" />

Una vez iniciado el contenedor, accedí al servidor desde el navegador utilizando la IP de la máquina virtual junto con el puerto 8096. Al entrar, apareció el asistente de configuración inicial de Jellyfin.

<img src="https://github.com/user-attachments/assets/a95173ab-4e37-46b8-bd66-02a0651fd5b8" />

En esta parte configuré el usuario administrador, el idioma y los ajustes básicos del servidor. Este paso es importante porque define cómo se va a gestionar el sistema y quién tendrá acceso a él.

<img src="https://github.com/user-attachments/assets/749d6f96-e252-4888-a3ca-0256b30892eb" />

Después pasé a configurar la biblioteca multimedia. En este caso elegí crear una biblioteca de tipo música y asigné la ruta /media, que previamente estaba enlazada con una carpeta del sistema mediante Docker.

<img src="https://github.com/user-attachments/assets/6d050115-d06b-41b7-baa2-d298fa271dd1" />

Una vez creada la biblioteca, preparé el contenido multimedia. Para ello copié un archivo de audio dentro de la carpeta ~/jellyfin/media, que es la que está conectada con el contenedor. Al hacer esto, Jellyfin puede detectar automáticamente los archivos disponibles.

<img src="https://github.com/user-attachments/assets/ac03dc98-ec65-4c91-a7db-e2251a35c3b7" />

Después de añadir el archivo, volví a Jellyfin y comprobé que la biblioteca ya aparecía en el panel principal. En este punto el sistema ya estaba funcionando correctamente y mostrando el contenido disponible.

<img src="https://github.com/user-attachments/assets/6d589779-517a-4beb-acc1-8ee9eee75f97" />

A continuación accedí a la biblioteca y verifiqué que el archivo de audio se había detectado correctamente. Desde aquí ya se podía reproducir directamente dentro del navegador.

<img src="https://github.com/user-attachments/assets/962847fa-b9b2-4c20-85bc-f5c19c288ef4" />

Después realicé una prueba de conexión desde un dispositivo móvil instalando la aplicación de Jellyfin. Introduje la dirección IP del servidor junto con el puerto para poder conectarme desde fuera del navegador.

<img src="https://github.com/user-attachments/assets/1b16d0bd-b6df-4f42-9570-b31adb1527d8" />

Al principio tuve un problema porque el móvil no estaba en la misma red que la máquina virtual, por lo que no podía acceder al servidor. Una vez conecté ambos dispositivos a la misma red WiFi, la conexión funcionó correctamente.

<img src="https://github.com/user-attachments/assets/4623028c-6f61-4f19-82ca-af7443f4a58e" />

Finalmente comprobé que desde el móvil podía ver la biblioteca de música y acceder al archivo añadido. Esto confirmó que el servidor Jellyfin estaba funcionando correctamente y que se podía acceder tanto desde el navegador como desde otros dispositivos dentro de la red.

<img src="https://github.com/user-attachments/assets/3568faf3-6da3-4e88-bae7-8a5397689d38" />

En el resultado final se puede ver todo el sistema funcionando: el servidor activo, la biblioteca creada, el archivo detectado y la conexión desde el móvil, lo que completa toda la parte práctica de la actividad.

<img src="https://github.com/user-attachments/assets/a35e23f2-78e9-4520-a3b2-d10273f37936" /> <img src="https://github.com/user-attachments/assets/acb832ab-e513-4d85-be20-f21c43caac0b" /> <img src="https://github.com/user-attachments/assets/4531cc75-d0ce-45da-bec4-da0ce4b7bb26" />




