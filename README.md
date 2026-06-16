# Practicas_Recuperacion

 He realizado los ejercicios de la practica de DNS. 
 
Ejercicio 1:

En el primer ejercicio he realizado la instalación y configuracion de ambos servidores. En el servidor primario he creado las zonas directas e indirectas del servidor. 
Posteriormente en el servidor cliente he indicado que es un servidor esclavo (slave), y el cual recibe la información del servidor primario.

Posteriormente he configurado las zonas locales del servidor esclavo, con las ips apuntando al servidor primario y con las zonas del servidor primario.

Por ultimo he confirmado que se realizaban transferencias ente el servidor primario y el esclavo, visualizandolo en la ruta /var/log/syslog.

Ejercicio 2:

En el segundo ejercicio he configurado los servidores para que se sincronicen con las siguientes caracteristicas:
-Que la version tenga el formato año_mes_dia_version
-Que el maestro no informe automaticamente, sino que el esclavo tiene que esperar 10 minutos 
-Comprobamos que a la hora de añadir, eliminar un registro en el servidor primario se actualiza en el servidor esclavo.
-Que el funcionamiento y resolucion funcione tanto en el maestro como en el esclavo.

Ejercicio 3:

He configurado para que el servidor maestro envie a el servidor esclavo aquellas consultas que no pueda solucionar el servidor mestro.

Modificando el FQDN y reenviando las consultas a otros servidores publicos.

Ejercicio 4:

No me ha dado tiempo a realizarlo.



PRACTICA DE HTTP:

Ejercicio 1:

En el primer ejercicio he creado las zonas Web1 y Web2, he configurado. No me ha dado tiempo a realizar nada más.
