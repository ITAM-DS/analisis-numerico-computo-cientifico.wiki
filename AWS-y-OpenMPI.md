Una vez configurados los servicios básicos de AWS [aquí]() a continuación se presenta al servicio de Autoscaling para configurar nodos que tengan mismas características (sistema operativo, cantidad de memoria y de disco) y se creará una configuración de lanzamiento para que al iniciar instancias de Autoscaling se instale el software necesario para uso de OpenMPI.

# 6. AutoScaling.

## 6.2 Crear imagen de OpenMPI

Ir a Instances, launch instance:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/s5asusukv0ldred/1_create_ami_1.png?dl=0" alt="createimage1" heigth="500" width="500">
</p>

Seleccionar Ubuntu 16.04:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/tqxvzjufv9uvje7/1_create_ami_2.png?dl=0" alt="createimage2" heigth="500" width="500">
</p>

Elegir instancia tipo t2.micro:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/xown850ad2ree50/1_create_ami_3.png?dl=0" alt="createimage3" heigth="500" width="500">
</p>


Llenar los campos con la siguiente información (el tutorial se hizo en diferentes tiempos, por ello aparece un nombre de vpc, subnet y role diferentes, usar los que fueron creados en los pasos anteriores)

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/y65xku1jsx3zxsz/1_create_ami_4.png?dl=0" alt="createimage4" heigth="500" width="500">
</p>


<p align="center">
<img src="https://dl.dropboxusercontent.com/s/2fis6rddhx8absi/1_create_ami_5.png?dl=0" alt="createimage5" heigth="500" width="500">
</p>

Desplazarse en esa misma página hacia abajo, a la sección de Advanced Details y colocar en User Data lo siguiente: **(modificar las variables de region, dns_efs, name_instance de acuerdo al caso de cada persona)**

```
#!/bin/bash
region=us-west-2
name_instance=tutorial-node
dns_efs=fs-f239925b.efs.us-west-2.amazonaws.com
apt-get update
apt-get install -y awscli nfs-common openssh-server git htop build-essential nano
wget https://s3.amazonaws.com/ec2-downloads-windows/SSMAgent/latest/debian_amd64/amazon-ssm-agent.deb
dpkg -i amazon-ssm-agent.deb
systemctl enable amazon-ssm-agent
mkdir -p /carpeta_compartida/
mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2 $dns_efs:/ /carpeta_compartida
mkdir -p /carpeta_compartida/openmpi/
INSTANCE_ID=$(curl -s http://169.254.169.254/latest/meta-data/instance-id)
PUBLIC_IP=$(curl -s http://169.254.169.254/latest/meta-data/public-ipv4)
aws ec2 create-tags --resources $INSTANCE_ID --tag Key=Name,Value=$name_instance-$PUBLIC_IP --region=$region
service ssh start
file_ompi=$(wget https://www.open-mpi.org/software/ompi/v3.0/downloads/ -q -O -|grep -m 1 .tar.gz|sed -n 's/.*"\(openmpi.*\)".*/\1/;p')
dir_ompi=$(basename -s ".tar.gz" $file_ompi)
#OPENMPI:
if [ ! -d "/home/ubuntu/openmpi/$dir_ompi" ]; then 
mkdir -p /home/ubuntu/openmpi
wget https://www.open-mpi.org/software/ompi/v3.0/downloads/$file_ompi -P /home/ubuntu/openmpi
cd /home/ubuntu/openmpi && tar -xzvf $file_ompi
fi
#Installation for every node:
cd /home/ubuntu/openmpi/$dir_ompi && ./configure --prefix=/home/ubuntu/openmpi/$dir_ompi -with-sge && make all install
echo PATH=/home/ubuntu/openmpi/$dir_ompi/bin:$PATH >> /home/ubuntu/.profile
echo LD_LIBRARY_PATH=/home/ubuntu/openmpi/$dir_ompi/lib:$LD_LIBRARY_PATH >> /home/ubuntu/.profile
chmod -R gou+wrx /carpeta_compartida
```

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/3uqc3erv9greeqk/1_create_ami_6.png?dl=0" alt="createimage6" heigth="500" width="500">
</p>

Dar Next y elegir 15 gb de size: **(este size es útil para este tutorial, modificar de acuerdo al caso de cada persona)**

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/z5osbddj3u1y78y/1_create_ami_7.png?dl=0" alt="createimage7" heigth="500" width="500">
</p>

Dar Next y se puede crear un Tag con la información siguiente (esto no es necesario, pero ayuda a identificar a la instancia)


<p align="center">
<img src="https://dl.dropboxusercontent.com/s/6gsqoklwqpvnmcm/1_create_ami_8.png?dl=0" alt="createimage8" heigth="500" width="500">
</p>

Elegimos el security group creado:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/22ktwlnqzn9psk2/2_autoscaling_7b.png?dl=0" alt="createimage9" heigth="500" width="500">
</p>

Dar Review and Launch:

<p align="center">
<img src="
https://dl.dropboxusercontent.com/s/lnkxqmh1zb0uffs/1_create_ami_10.png?dl=0" alt="createimage10" heigth="500" width="500">
</p>

Damos Review y luego create launch configuration y aparecerá la siguiente pantalla en la que elegimos la key pair y damos check en la caja y launch instance:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/dcbsxu3rfbma695/1_create_ami_11b.png?dl=0" alt="createimage11" heigth="500" width="500">
</p>

Seleccionar el Public DNS de esta instancia para conectarse a ella:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/atijmmokdccuwip/1_create_ami_14.png?dl=0" alt="createimage12" heigth="500" width="500">
</p>

(Recordar que es necesario el tutorial-key.pem y que tenga un chmod 400)

```
$chmod 400 tutorial-key.pem
```

```
$ssh -i tutorial-key.pem ubuntu@<public DNS>
```
Debería de aparecer una pantalla en la terminal similar a la siguiente:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/d6fbtjl65op9z5r/1_create_ami_16.png?dl=0" alt="createimage13" heigth="500" width="500">
</p>

Podemos ejecutar el siguiente comando:

```
$tail -f /var/log/cloud-init-output.log
```

y esperar a su finalización:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/z03gpjcy87ft3cn/1_create_ami_19.png?dl=0" alt="createimage14" heigth="500" width="500">
</p>

Regresar a la consola y seleccionar el botón de Actions y Create Image:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/swpeqd31r61j0vk/1_create_ami_20b.png?dl=0" alt="createimage15" heigth="500" width="500">
</p>

En esta ventana rellenar los campos con la información siguiente:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/jmumsjc6sclrqjg/1_create_ami_21.png?dl=0" alt="createimage16" heigth="500" width="500">
</p>

Aparecerá la ventana siguiente en la que registramos el id de la AMI creada si deseamos y damos Close:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/ukxbcnywdy27tez/1_create_ami_22.png?dl=0" alt="createimage17" heigth="500" width="500">
</p>

Nos dirigimos a la sección de AMI y debería de aparecer la imagen con un status pending o available:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/dv0y5s8hyzgtuqo/1_create_ami_23.png?dl=0" alt="createimage18" heigth="500" width="500">
</p>

También podemos ir a la sección de snapshot para revisar que también se creó:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/w1uwje9kjgx0fwh/1_create_ami_24.png?dl=0" alt="createimage19" heigth="500" width="500">
</p>

Una vez creada la AMI y su snapshot podemos regresar a Instances y en el botón de Actions seleccionar Instance State, Terminate:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/erkp3ua15dgxw5n/1_create_ami_25.png?dl=0" alt="createimage20" heigth="500" width="500">
</p>

Y en la ventana de pregunta de Terminate Instances, dar Yes, Terminate



## 6.3 Crear nodos de OpenMPI

Ir al servicio de Autoscaling de Launch Configurations:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/1lcbo6a3rh1gj7a/autoscaling_launch_9.png?dl=0" alt="launchnodos8" heigth="500" width="500">
</p>

Dar Create Autoscaling Group:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/qrlfh8j4su7731q/autoscaling_launch_10.png?dl=0" alt="launchnodos9" heigth="500" width="500">
</p>

## 6.3.1 Crear un Launch Configuration para los nodos de trabajo.

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/9nsx4wcocjhv6sp/autoscaling_launch_11.png?dl=0" alt="launchnodos10" heigth="500" width="500">
</p>

Elegir AMI de OpenMPI que se creó en el paso 6:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/56e9q3dt4azmf27/2_autoscaling_2.png?dl=0" alt="launchnodos11" heigth="500" width="500">
</p>

Usamos máquinas **t2.medium** para los nodos: (pero puede ser diferente tipo)

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/g32f83cxgsghofx/2_autoscaling_3.png?dl=0" alt="launchnodos12" heigth="500" width="500">
</p>

En el paso 3 llenamos las celdas con la siguiente información:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/b0uvwgs9982ez8w/autoscaling_launch_14.png?dl=0" alt="launchnodos13" heigth="500" width="500">
</p>

En Advanced Details colocamos lo siguiente para el **User data**:

**(Modificar las variables de region, dns_efs, name_instance de acuerdo al caso de cada persona)**

```
#!/bin/bash
region=us-west-2
dns_efs=fs-b29d3c1b.efs.us-west-2.amazonaws.com
name_instance=tutorial-node
apt-get update
mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2 $dns_efs:/ /carpeta_compartida
INSTANCE_ID=$(curl -s http://169.254.169.254/latest/meta-data/instance-id)
PUBLIC_IP=$(curl -s http://169.254.169.254/latest/meta-data/public-ipv4)
aws ec2 create-tags --resources $INSTANCE_ID --tag Key=Name,Value=$name_instance-$PUBLIC_IP --region=$region
service ssh start
chmod -R gou+wrx /carpeta_compartida
```

Elegimos la opción Assign a public IP address to every instance

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/z1tyr3k768nbesq/2_autoscaling_5.png?dl=0" alt="launchnodos15" heigth="500" width="500">
</p>

Damos siguiente y llenamos con: **(Podemos modificar el size de 15 gb, para el tutorial es suficiente 15gb)**

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/ya4dxpsrxoirlgw/2_autoscaling_6.png?dl=0" alt="autnodos16" heigth="500" width="500">
</p>


Elegimos el security group creado:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/22ktwlnqzn9psk2/2_autoscaling_7b.png?dl=0" alt="launchnodos17" heigth="500" width="500">
</p>

Damos Review y luego create launch configuration y aparecerá la siguiente pantalla en la que elegimos la key pair y damos check en la caja:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/6veuoqza0dsjxi6/2_autoscaling_9b.png?dl=0" alt="launchnodos19" heigth="500" width="500">
</p>

después de unos segundos aparecerá la pantalla de creación del Autoscaling Group:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/zvi0lkz3jsr1lbj/autoscaling_group_1.png?dl=0" alt="groupnodos1" heigth="500" width="500">
</p>

Llenamos las celdas con la siguiente información, queremos 3 instancias para los nodos trabajadores:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/ygo0r11quafu2du/autoscaling_group_2.png?dl=0" alt="groupnodos2" heigth="500" width="500">
</p>

Damos siguiente para el paso 2 en el que dejamos el default:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/aobt4vfjk35jopx/autoscaling_group_3.png?dl=0" alt="groupnodos3" heigth="500" width="500">
</p>

Dejamos el default en el paso 3:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/b6c483li4vd7932/autoscaling_group_4.png?dl=0" alt="groupnodos4" heigth="500" width="500">
</p>

En el paso 4 llenamos las celdas con la siguiente información: **Key** es **Type** y **Value** es **ompi_node**

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/7yz30omonxgkp5g/2_autoscaling_14.png?dl=0" alt="groupnodos5" heigth="500" width="500">
</p>

Damos Review, Create Auto Scaling group:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/rurbd4vq5jkw2r8/autoscaling_group_7.png?dl=0" alt="groupnodos7" heigth="500" width="500">
</p>


Si quisiéramos modificar el número de instancias damos en Edit y modificamos los valores en Desired, Min o Max; el valor de Desired es el número de instancias que se levantarán:


<p align="center">
<img src="https://dl.dropboxusercontent.com/s/ejlp3a033lv06s4/autoscaling_group_10.png?dl=0" alt="groupnodos10" heigth="500" width="500">
</p>

Elegimos Instances en las opciones del lado izquierdo de EC2:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/96l3lwd9w8fa81e/autoscaling_group_11.png?dl=0" alt="groupnodos11" heigth="500" width="500">
</p>

Y observamos que tenemos 3 instancias corriendo:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/17kpikg37zwd8hf/autoscaling_group_12.png?dl=0" alt="groupnodos12" heigth="500" width="500">
</p>

Podemos seleccionar una de ellas para ver sus características:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/oyoxxhwb168kpco/autoscaling_group_13.png?dl=0" alt="groupnodos13" heigth="500" width="500">
</p>

Si queremos hacer un login a esta instancia, recordamos la Ipv4 DNS pública y damos click en el botón de Connect para desde una terminal hacer chmod y ssh.

# 7.RunCommand

Elegimos en EC2 el servicio:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/yurupziia2c9v4f/3_rcmmd_2.png?dl=0" alt="groupnodos13" heigth="500" width="500">
</p>


Seleccionamos AWS Run Shell Script:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/ctsnwoz0whikakf/3_rcmmd_3.png?dl=0" alt="groupnodos13" heigth="500" width="500">
</p>

Elegimos una instancia (cualquiera), colocar **1 en Execute** y lo siguiente en commands: 

**(Modificar las variables de key_pem, region, name_instance, type_value, slots de acuerdo al caso de cada persona)**

**La variable type_value es el Tag que se utilizó en la configuración del Autoscaling group, Key, Value y la variable slots determina el número de cores a utilizar en cada nodo**

```
#!/bin/bash
export key_pem=tutorial-key.pem
region=us-west-2
name_instance=tutorial-master
type_value=ompi_node
export slots=1
INSTANCE_ID=$(curl -s http://169.254.169.254/latest/meta-data/instance-id)
PUBLIC_IP=$(curl -s http://169.254.169.254/latest/meta-data/public-ipv4)
aws ec2 create-tags --resources $INSTANCE_ID --tag Key=Name,Value=$name_instance-$PUBLIC_IP --region=$region
aws ec2 describe-instances --region=$region --filter Name=tag:Type,Values=$type_value --query 'Reservations[].Instances[].PrivateDnsName' |grep compute| cut -d'"' -f2|grep -v $(hostname) > /carpeta_compartida/openmpi/private_ips_nodes.txt
touch /home/ubuntu/.ssh/config
private_ip_master=$(hostname).$region.compute.internal
echo -e "Host master\nHostname $private_ip_master\nUser ubuntu\nIdentityFile /home/ubuntu/$key_pem\nStrictHostKeyChecking no" > /home/ubuntu/.ssh/config
echo -e "master slots=$slots" > /carpeta_compartida/openmpi/hosts
/bin/bash -c 'count=1;slots=$slots;key_pem=$key_pem;for ip in $(cat /carpeta_compartida/openmpi/private_ips_nodes.txt);do echo -e "Host nodo$(echo $count)\nHostname $ip\nUser ubuntu\nIdentityFile /home/ubuntu/$(echo $key_pem)\nStrictHostKeyChecking no" >> /home/ubuntu/.ssh/config;echo "nodo$(echo $count) slots=$slots" >> /carpeta_compartida/openmpi/hosts;((count++));done'


```

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/nbd17d1xcditwo8/3_rcmmd_5.png?dl=0" alt="groupnodos13" heigth="500" width="500">
</p>

Observa que el bash script anterior:

* Identificará con nombre tutorial-master en la instancia que se ejecute tal script.

* Creará en la ruta **/carpeta_compartida/openmpi/** el archivo **hosts** que contendrá aquellas instancias encargadas de ejecutar programas de openMPI y el número de slots, en este caso 1:

```
master slots=1
nodo1 slots=1
nodo2 slots=1
nodo3 slots=1
```

Modificar este archivo de acuerdo al caso de cada persona.

* En la ruta **/carpeta_compartida/openmpi/** se encuentra el archivo **private_ips_nodes.txt** que contiene las IP privadas de cada instancia.

* En la ruta **/home/ubuntu/.ssh/** de la instancia en la que se ejecutó el RunCommand se encuentra el archivo **config** que contiene información del tipo:

```
Host master
Hostname <ip de master>
User ubuntu
IdentityFile /home/ubuntu/tutorial-key.pem
StrictHostKeyChecking no
Host nodo1
Hostname <ip de nodo1>
User ubuntu
IdentityFile /home/ubuntu/tutorial-key.pem
StrictHostKeyChecking no
Host nodo2
Hostname <ip de nodo2>
User ubuntu
IdentityFile /home/ubuntu/tutorial-key.pem
StrictHostKeyChecking no
Host nodo3
Hostname <ip de nodo3>
User ubuntu
IdentityFile /home/ubuntu/tutorial-key.pem
StrictHostKeyChecking no
```

Al dar view result debería aparecer:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/81huyvp64ef1ea6/3_rcmmd_7.png?dl=0" alt="groupnodos13" heigth="500" width="500">
</p>


# 8. Pruebas de lanzamientos

Hacer ssh a la instancia de master y realizar lo siguiente:

## Crear directorio ejemplos con la instrucción:

```
$mkdir -p /carpeta_compartida/openmpi/ejemplos/
```


## Crear llave de tutorial-key.pem (nano + chmod) en la ruta de /home/ubuntu

## Pruebas de ejecución:

Los programas de C se pueden obtener de [ejemplos](https://github.com/ITAM-DS/analisis-numerico-computo-cientifico/tree/master/C/extensiones_a_C/MPI/openMPI/ejemplos/1_send_receive_broadcast_reduce).

A continuación sólo se presentan los `.out` y para las siguientes ejecuciones **se asume** que los programas con sus correspondientes ejecutables se encuentran en la ruta: **$ruta_ompi/ejemplos/**

```
inst_ompi=$(which mpicc|sed -n 's/\(.*\)\/bin\/mpicc/\1/p')

ruta_ompi=/carpeta_compartida/openmpi

#prueba local de ejecución:
mpirun --prefix $inst_ompi $ruta_ompi/ejemplos/hello_clase.out 

#prueba de ejecución en nodo1: 
mpirun --prefix $inst_ompi -n 1 -H nodo1 $ruta_ompi/ejemplos/hello_clase.out

#prueba de ejecución 2 procesos en master y nodo1:
mpirun --prefix $inst_ompi -n 2 -H master,nodo1 $ruta_ompi/ejemplos/hello_clase.out

#prueba de ejecución 3 procesos de acuerdo al contenido del archivo $ruta_ompi/hosts:
mpirun --prefix $inst_ompi -machinefile $ruta_ompi/hosts -n 3 $ruta_ompi/ejemplos/hello_clase.out
mpirun --prefix $inst_ompi -machinefile $ruta_ompi/hosts -n 3 $ruta_ompi/ejemplos/trapecio_compuesto_mpi.out
```

# 9. Puntos a tomar en cuenta:

* Para terminar a las instancias ir al servicio de Autoscaling y colocar en Desired 0:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/ejlp3a033lv06s4/autoscaling_group_10.png?dl=0" alt="groupnodos10" heigth="500" width="500">
</p>

* Cada vez que se conectan a una red wifi y desean hacer log in a sus instancias, deben actualizar los security groups en la regla de ssh de acuerdo a su ip que obtienen de: http://checkip.amazonaws.com/

* Si terminan las instancias colocando en el servicio de Autoscaling el valor Desired = 0 y en otro tiempo quieren volver a levantar el clúster con opeMPI, sólo hay que colocar Desired = 5 (por ejemplo, o el número de instancias que ustedes deseen) y repetir el paso 7 de este tutorial "RunCommand".