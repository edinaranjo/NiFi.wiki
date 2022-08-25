**Creación de un Cluster de Apache NiFi**

***


**Versión utilizada:** nifi-1.11.4

Para la creación del cluster se utilizará como Sistema Operativo CentOS 7. 



Los nodos (servidores) tienen las siguientes direcciones IPv4:

* **nifi1:** 192.168.122.10
* **nifi2:** 192.168.122.20

**Nota:** Los nodos deben contar con salida a Internet para realizar las actualizaciones e instalación de paquetes adicionales.

Pasos a seguir (ambos equipos):


* **Paso 1:** Instalar el Sistema Operativo CentOS 7
* **Paso 2:** Actualizar con el comando _yum update -y_
~~~
# yum update -y
~~~


* Instalar openjdk 11

~~~
# yum install java-11-openjdk-devel -y
~~~

* Verificar la versión de java
~~~
# java -version
~~~
La salida debería verse algo similar a la siguiente:

~~~
openjdk version "11.0.4" 2019-07-16 LTS
 OpenJDK Runtime Environment 18.9 (build 11.0.4+11-LTS)
 OpenJDK 64-Bit Server VM 18.9 (build 11.0.4+11-LTS, mixed mode, sharing)
~~~

Si desea cambiar la versión predeterminada, use el comando de alternatives.
~~~
alternatives --config java
~~~

Se imprimirá en la pantalla una lista de todas las versiones de Java instaladas. Ingrese el número de versión que desea usar como predeterminado y presione Enter en su teclado.

* Crear la variable de entorno JAVA_HOME

  En el directorio donde se encuentra trabajando digite lo siguiente:

~~~
export JAVA_HOME="/usr/lib/jvm/java-11-openjdk"
~~~
La ubicación dependerá de donde se encuentre instalado java en su equipo.


* En el archivo /etc/hosts, agregar la siguiente información:
~~~
192.168.122.10  nifi1.example.com  nifi1
192.168.122.20  nifi2.example.com  nifi2
~~~

* En su directorio de trabajo descargue la carpeta con los archivos binarios de Apache NiFi
~~~
wget https://archive.apache.org/dist/nifi/1.11.4/nifi-1.11.4-bin.tar.gz 
~~~

* Descomprima el archivo descargado con el siguiente comando:
~~~
tar -zxvf nifi-1.11.4-bin.tar.gz 
~~~

* Ingrese al directorio generado luego de descomprimir el archivo
~~~
cd nifi-1.11.4-bin
~~~

* Ingrese al directorio conf y agregue la siguiente información al final del archivo zookeeper.properties
~~~
server.1=nifi1:2888:3888;2181
server.2=nifi2:2888:3888;2181
~~~

* Una vez editado el archivo zookeeper.properties, salga del directorio conf.

* Cree la siguiente ruta con el comando indicado a continuación:
~~~
mkdir -pv /state/zookeeper/
~~~

* Ejecute el siguiente comando en el servidor nifi1

~~~
echo 1 >> ./state/zookeeper/myid
~~~

Se debe ejecutar el mismo comando en el servidor nifi2, pero en este caso el valor será de 2

~~~
echo 2 >> ./state/zookeeper/myid
~~~

* Ingrese nuevamente al directorio conf y ejecute los siguientes cambios en el archivi nifi.properties
~~~
Para ambos servidores

nifi.state.management.embedded.zookeeper.start=true
nifi.zookeeper.connect.string=nifi1:2181,nifi2:2181
~~~

~~~
Para el servidor nifi1

nifi.cluster.is.node=true
nifi.cluster.node.address=nifi1
nifi.cluster.node.protocol.port=9991
nifi.cluster.node.load.balance.port=6342
nifi.remote.input.host=nifi1
nifi.remote.input.secure=false
nifi.remote.input.socket.port=10000
nifi.web.http.host=nifi1
~~~

~~~
Para el servidor nifi2

nifi.cluster.is.node=true
nifi.cluster.node.address=nifi2
nifi.cluster.node.protocol.port=9991
nifi.cluster.node.load.balance.port=6342
nifi.remote.input.host=nifi2
nifi.remote.input.secure=false
nifi.remote.input.socket.port=10000
nifi.web.http.host=nifi2

~~~

* Salir del directorio **conf** e ingresar al directorio **bin** .

* En ambos equipos ejecutar el siguiente comando:

~~~
./nifi.sh start &
~~~

* En caso de presentarse algun error, diríjase al directorio **logs** y ejecute el siguiente comando:

~~~
tail -f nifi-app.log
~~~

* Si no presenta ingín inconvieniente en el despliegue del clúster, abrá 2 navegadores web y digite lo siguiente en cada uno:

~~~
nifi1:  http://nifi1:8080
nifi2:  http://nifi1:8080
~~~

Nota: En caso de no resolver con el nombre, utilice la dirección IPv4 de cada servidor.