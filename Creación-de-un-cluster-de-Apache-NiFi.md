**Creación de un Cluster de Apache NiFi**

**Versión utilizada:** nifi-1.11.4

Para la creación del cluster se utilizará como Sistema Operativo CentOS 7. La prueba de conceptó será realizada en GNS3.



Los nodos tienen las siguientes direcciones IPv4:

* **nifi1:** 192.168.122.10
* **nifi2:** 192.168.122.20

Pasos a seguir:


* **Paso 1:** Instalar el Sistema Operativo CentOS 7
* **Paso 2:** Actualizar con el comando _yum update -y_
~~~
# yum update -y
~~~


* Instalar openjdk 11

~~~
# yum install java-11-openjdk-devel -y
~~~
