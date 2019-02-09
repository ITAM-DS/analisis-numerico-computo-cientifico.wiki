
# Lo siguiente se utiliza en una AMI Ubuntu 18.04 de AWS

## Docker

```
#!/bin/bash
region=<aquí colocar región en la que se lanzarán las instancias>
name_instance=mi-nodo
##install docker for ubuntu:
apt-get install -y apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
apt-get update
apt-get install -y python3-pip && pip3 install --upgrade pip==9.0.3 && pip3 install awscli --upgrade
apt-get install -y docker-ce
service docker start
##etiquetar instancia
INSTANCE_ID=$(curl -s http://169.254.169.254/latest/meta-data/instance-id)
PUBLIC_IP=$(curl -s http://169.254.169.254/latest/meta-data/public-ipv4)
aws ec2 create-tags --resources $INSTANCE_ID --tag Key=Name,Value=$name_instance-$PUBLIC_IP --region=$region
```

## Rstudio

```
#!/bin/bash
region=<aquí colocar región en la que se lanzarán las instancias>
name_instance=mi_instancia
##install docker for ubuntu:
apt-get install -y apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
apt-get update
apt-get install -y docker-ce
service docker start
##etiquetar instancia
INSTANCE_ID=$(curl -s http://169.254.169.254/latest/meta-data/instance-id)
PUBLIC_IP=$(curl -s http://169.254.169.254/latest/meta-data/public-ipv4)
aws ec2 create-tags --resources $INSTANCE_ID --tag Key=Name,Value=$name_instance-$PUBLIC_IP --region=$region
#rstudio:
mkdir -p /home/ubuntu/docker/
mkdir -p /home/ubuntu/rstudio_files
```

Una vez dentro de la instancia:

```
password_rocker=<elegir password>
nombre_contenedor=rstudio_contenedor

sudo docker run -d -p 8787:8787 -e PASSWORD=$password_rocker \
-v /home/ubuntu/rstudio_files:/home/rstudio/ --name $nombre_contenedor rocker/rstudio
```
Ir a su browser a la página:

```
<dns ipv4 instancia>:8787
```
(no olvidar habilitar este puerto para la ip de su máquina en los security groups).

para detener contenedor: 

```
sudo docker stop $nombre_contenedor
```

para remover contenedor:

sudo docker rm $nombre_contenedor
```

## Jupyterlab

En la instancia:

```
mkdir /home/ubuntu/jupyter

cd /home/ubuntu/jupyter

nano Dockerfile
```

Copiar y pegar lo siguiente:

```
FROM ubuntu:bionic

RUN apt-get update && export DEBIAN_FRONTEND=noninteractive && echo "America/Mexico_City" > /etc/timezone && apt-get install -y tzdata

RUN apt-get update && apt-get install -y \
            sudo \
            nano \
            python3-dev \
            python3-pip \
            python3-setuptools \
            nodejs && pip3 install --upgrade pip  

RUN groupadd miuser
RUN useradd miuser -g miuser -m -s /bin/bash
RUN echo 'miuser ALL=(ALL:ALL) NOPASSWD:ALL' | (EDITOR='tee -a' visudo)
RUN echo 'miuser:miuser' | chpasswd
RUN pip3 install jupyter jupyterlab --upgrade
USER miuser
RUN jupyter notebook --generate-config && sed -i 's/#c.NotebookApp.port = .*/c.NotebookApp.port = 9999/' /home/miuser/.jupyter/jupyter_notebook_config.py
```

En la instancia:

```
nombre_imagen=jupyter_image
nombre_contenedor=jupyter_contenedor
```

Construir la imagen:

```
sudo docker build . -t $nombre_imagen
```

Una vez finalizada la construcción ejecutar:

```
sudo docker run -w=/home/miuser/ -p 9999:9999 -v /home/ubuntu/jupyter:/home/miuser --name $nombre_contenedor -dit $nombre_imagen jupyter lab --ip=0.0.0.0 --no-browser
```

Para acceder copiar el token haciendo:

```
sudo docker logs $nombre_contenedor
```

Ir a su browser a la página:

```
<dns ipv4 instancia>:9999/?<token>
```

(no olvidar habilitar este puerto para la ip de su máquina en los security groups).