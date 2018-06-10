Políticas que el administrador de la cuenta debe otorgar al tutorial_user.

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/0onvaeed66zqtue/user_%20permissions.png?dl=0" alt="permisos" heigth="500" width="500">
</p>

La política con nombre ```launchInstance``` permite a los users lanzar una instancia con un role desde la consola de AWS. La política incluye wildcards (*) que permite a un user pasar cualquier role y realizar cualquier accion de Amazon EC2. La acción ListInstanceProfiles permite a los user ver todos los roles que están disponibles en la cuenta de AWS.

```
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": [
      "iam:PassRole",
      "iam:ListInstanceProfiles",
      "ec2:*"
    ],
    "Resource": "*"
  }]
}
```

# 5. Subnet group para la Base de datos

Elegimos el servicio RDS:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/yrzpm6k1dzat18x/3c_subnet_db1.png?dl=0" alt="sbdb1" heigth="500" width="500">
</p>

Seleccionamos Subnet Groups:

Elegimos el servicio RDS:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/61lc5n87pu4epjw/3c_subnet_db2.png?dl=0" alt="sbdb2" heigth="500" width="500">
</p>

Y en Create DB Subnet Group:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/uitqnortiflz016/3c_subnet_db3.png?dl=0" alt="sbdb3" heigth="500" width="500">
</p>

Llenamos los campos como sigue, eligiendo las subnets de las dos zonas que hemos creado previamente y seleccionando Add:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/hdva6k5wcpgbnza/3c_subnet_db4.png?dl=0" alt="sbdb4" heigth="500" width="500">
</p>

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/0j2yh4xx3arv2r4/3c_subnet_db5.png?dl=0" alt="sbdb5" heigth="500" width="500">
</p>

Y tener así:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/pain2dhxgqjnd1e/3c_subnet_db6.png?dl=0" alt="sbdb6" heigth="500" width="500">
</p>

Al seleccionar Create tendremos:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/19av4jpfjdqa2bx/3c_subnet_db7.png?dl=0" alt="sbdb7" heigth="500" width="500">
</p>

Si seleccionamos Edit podemos ver diferentes propiedades del subnet group creado:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/nz98vkbm8q73tps/3c_subnet_db8.png?dl=0" alt="sbdb8" heigth="500" width="500">
</p>

# 6. Relational Database System

Seleccionamos Instances:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/4tftyk497dn4wl1/3d_rds1.png?dl=0" alt="rds1" heigth="500" width="500">
</p>

Elegimos Launch Db Instance:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/isc0426o63g1sx0/3d_rds2.png?dl=0" alt="rds2" heigth="500" width="500">
</p>

Tenemos para elegir diferentes Engine, elegimos PostgreSql:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/hr83luowi5q8lvm/3d_rds3.png?dl=0" alt="rds3" heigth="500" width="500">
</p>

Para ejemplo de este tutorial seleccionamos Dev/Test:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/tiixaz9fqfxz64z/3d_rds4.png?dl=0" alt="rds4" heigth="500" width="500">
</p>

En el paso 3 se preguntará lo siguiente:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/vujpuwjh75h0j71/3d_rds5.png?dl=0" alt="rds5" heigth="500" width="500">
</p>


Llenamos los campos con los datos:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/41uga6h0w9s42d4/3d_rds6.png?dl=0" alt="rds6" heigth="500" width="500">
</p>

Elegimos identificador, username, password de la base de datos:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/im1jgxpo8xptezo/3d_rds7.png?dl=0" alt="rds7" heigth="500" width="500">
</p>

En el paso 4 tendremos que llenar los siguientes campos:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/r9jpne8ndddp1sw/3d_rds8.png?dl=0" alt="rds8" heigth="500" width="500">
</p>

tenemos entonces:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/9kax9r9u4zudwhm/3d_rds9.png?dl=0" alt="rds9" heigth="500" width="500">
</p>

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/ki0kgzj52h8bkgz/3d_rds10.png?dl=0" alt="rds10" heigth="500" width="500">
</p>

Seleccionamos Launch DB Instances y esperamos:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/pdkg1spx9y6m441/3d_rds11.png?dl=0" alt="rds11" heigth="500" width="500">
</p>

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/60kwp1n2izv1c4l/3d_rds12.png?dl=0" alt="rds12" heigth="500" width="500">
</p>

Tendremos la DB Instance creada:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/b7t6u3o1sloyqam/3d_rds13.png?dl=0" alt="rds13" heigth="500" width="500">
</p>

En la pestaña de Instance Actions podemos dar en See Details:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/h44dozaprnjkduh/3d_rds14.png?dl=0" alt="rds14" heigth="500" width="500">
</p>

y ver diferentes propiedades de la DB Instance:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/r50a76dxw69l0jv/3d_rds15.png?dl=0" alt="rds15" heigth="500" width="500">
</p>

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/r2hjtade7ji98jm/3d_rds16.png?dl=0" alt="rds16" heigth="500" width="500">
</p>

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/pzh17xo3wd1npy4/3d_rds17.png?dl=0" alt="rds17" heigth="500" width="500">
</p>

# 8. Elastic IP.

Elegir VPC en los servicios:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/vsluohs9z64028i/elastic_ip_1.png?dl=0" alt="elip1" heigth="500" width="500">
</p>

Elegir Elastic Ips:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/nq940ux9io128vl/elastic_ip_2.png?dl=0" alt="elip2" heigth="500" width="500">
</p>

Elegir Allocate new address:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/qfmcv140iw9cs2k/elastic_ip_3.png?dl=0" alt="elip3" heigth="500" width="500">
</p>


<p align="center">
<img src="https://dl.dropboxusercontent.com/s/t62nza6uevkwcw9/elastic_ip_4.png?dl=0" alt="elip4" heigth="500" width="500">
</p>

Dar Close y se obtiene la pantalla siguiente:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/d8oe4vprwm8xyij/elastic_ip_5.png?dl=0" alt="elip5" heigth="500" width="500">
</p>

Recordar el Allocation ID: **eipalloc-36c4160b**

Recordar la Elastic IP: **52.33.110.254**

# 9. Política para asociar una Elastic IP.

Seleccionar servicio IAM:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/ih2agn048uacwtl/policy_1.png?dl=0" alt="poli_elip1" heigth="500" width="500">
</p>


<p align="center">
<img src="https://dl.dropboxusercontent.com/s/vlxwpfdov95pg2b/policy_2.png?dl=0" alt="poli_elip2" heigth="500" width="500">
</p>


Seleccionar Policies y observar que IAM no depende de regiones:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/tqganmyyko67onj/policy_4.png?dl=0" alt="poli_elip3" heigth="500" width="500">
</p>

Seleccionar Create policy y Create Your Own Policy:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/dwrhrxa71bp0rym/policy_5.png?dl=0" alt="poli_elip4" heigth="500" width="500">
</p>

Llenar campos siguientes y colocar la siguiente policy en Policy Document:

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ec2:AssociateAddress"
            ],
            "Resource": "*"
        }
    ]
}

```

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/pxs9u8p902yrijh/policy_6.png?dl=0" alt="poli_elip5" heigth="500" width="500">
</p>

Dar Create Policy y en Filter seleccionar Customer managed para ver la policy creada:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/mb2wxtt0hga7zbo/policy_8.png?dl=0" alt="poli_elip6" heigth="500" width="500">
</p>


<p align="center">
<img src="https://dl.dropboxusercontent.com/s/qfvvxzevx1qmdiy/policy_9.png?dl=0" alt="poli_elip7" heigth="500" width="500">
</p>

# 10. Crear bucket tutorial-s3-oregon.

Ir a servicio S3:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/0oz6nwk3xutg6k6/s3_1.png?dl=0" alt="s3_1" heigth="500" width="500">
</p>

Seleccionar Create bucket y observar que S3 no depende de regiones:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/5u6fpll7yzif8x4/s3_2.png?dl=0" alt="s3_2" heigth="500" width="500">
</p>

Rellenar campos:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/we7l0vfxnr8pwox/s3_4.png?dl=0" alt="s3_3" heigth="500" width="500">
</p>

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/yjgxu54bzkh5edf/s3_5.png?dl=0" alt="s3_4" heigth="500" width="500">
</p>


<p align="center">
<img src="https://dl.dropboxusercontent.com/s/va4mtcq31d1pv5j/s3_6.png?dl=0" alt="s3_5" heigth="500" width="500">
</p>

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/v5jpoefhujawcnv/s3_7.png?dl=0" alt="s3_6" heigth="500" width="500">
</p>

y dar Create bucket al finalizar el paso 4. Obtendremos la pantalla:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/cysm5vybsg52ih9/s3_8.png?dl=0" alt="s3_7" heigth="500" width="500">
</p>

Al entrar al bucket es posible ver más opciones:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/owidhhhbya18nbd/s3_9.png?dl=0" alt="s3_8" heigth="500" width="500">
</p>

# 11. Política de lectura, escritura, listado de un bucket de S3. 

Seleccionar servicio de IAM:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/wv4m9jqkvjix0iv/s3_policy_1.png?dl=0" alt="poli_s3_1" heigth="500" width="500">
</p>

Ir a Policies y dar Create Policy:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/58b5grzl91dr5ew/s3_policy_2.png?dl=0" alt="poli_s3_2" heigth="500" width="500">
</p>

Dar Create Your Own Policy:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/xv5yimyh18y5c7d/s3_policy_3.png?dl=0" alt="poli_s3_3" heigth="500" width="500">
</p>

Llenar campos y en Policy Document pegar la siguiente policy:

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket",
                "s3:GetBucketLocation"
            ],
            "Resource": ["arn:aws:s3:::tutorial-s3-oregon"]
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject",
                "s3:DeleteObject"
            ],
            "Resource": ["arn:aws:s3:::tutorial-s3-oregon/*"]
        }
    ]
}
```

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/qhkv3xih8lrz1n8/s3_policy_4.png?dl=0" alt="poli_s3_4" heigth="500" width="500">
</p>

Una vez creada la Policy se selecciona Filter y Customer Managed para verla:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/297l58zalofld87/s3_policy_5.png?dl=0" alt="poli_s3_5" heigth="500" width="500">
</p>

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/d33ks3esb0rexmr/s3_policy_6.png?dl=0" alt="poli_s3_6" heigth="500" width="500">
</p>

# 12. Role y attach de políticas de 6., 8., AmazonEC2FullAcess, AmazonEC2RoleForSSM. 

Ir a servicio IAM:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/i8kurf9w03ze321/role_1.png?dl=0" alt="attach1" heigth="500" width="500">
</p>

Seleccionar Roles y Create New Role:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/lhlb7azgdnyeoxl/role_3.png?dl=0" alt="attach2" heigth="500" width="500">
</p>

Seleccionar Amazon EC2:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/7n4sqc4ybmhkb5q/role_4.png?dl=0" alt="attach3" heigth="500" width="500">
</p>

En Attach Policy seleccionar Filter Customer Managed y seleccionar las policies tutorial_associate_elastic_ip y tutorial_s3_read_write_list_oregon:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/p19a3mo1lcrfnea/role_6.png?dl=0" alt="attach4" heigth="500" width="500">
</p>

Llenar campos:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/zijxsn09e0ym4w0/role_7.png?dl=0" alt="attach5" heigth="500" width="500">
</p>

dar Create role y seleccionar el role creado en la pantalla:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/nzb6ox28zwm08ts/role_8.png?dl=0" alt="attach6" heigth="500" width="500">
</p>

Tenemos un Summary:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/0lrha8fbdjoxa4a/role_9.png?dl=0" alt="attach7" heigth="500" width="500">
</p>

Dar click en Attach Policy y seleccionar AmazonEC2FullAccess y AmazonEC2RoleforSSM:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/q8hdhkv8gjpg0cd/role_10.png?dl=0" alt="attach8" heigth="500" width="500">
</p>

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/8bb1bd1d7k004sv/role_11.png?dl=0" alt="attach9" heigth="500" width="500">
</p>


## 13.1 Crear un Launch Configuration para los nodos de trabajo.

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/9nsx4wcocjhv6sp/autoscaling_launch_11.png?dl=0" alt="launchnodos10" heigth="500" width="500">
</p>

Elegir AMI de Ubuntu 16.04:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/ffvas35f577xgnf/10_ubuntu_ami_aws.png?dl=0" alt="launchnodos11" heigth="500" width="500">
</p>

Usamos máquinas **t2.small** para los nodos:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/u38fsz349l1rjyr/autoscaling_launch_13.png?dl=0" alt="launchnodos12" heigth="500" width="500">
</p>

En el paso 3 llenamos las celdas con la siguiente información:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/b0uvwgs9982ez8w/autoscaling_launch_14.png?dl=0" alt="launchnodos13" heigth="500" width="500">
</p>

En Advanced Details colocamos lo siguiente para el **User data**:
Escribir el DNS de EFS **fs-b29d3c1b.efs.us-west-2.amazonaws.com**, el public DNS de master que involucra la Elastic IP 52.33.110.254: **ec2-52-33-110-254.us-west-2.compute.amazonaws.com** y recordar que se encuentra en **us-west-2** en lo siguiente:

```
#!/bin/bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
apt-get update
apt-cache policy docker-ce
apt-get install -y docker-ce awscli nfs-common openssh-server git htop
service docker start
pushd /tmp
wget https://s3.amazonaws.com/ec2-downloads-windows/SSMAgent/latest/debian_amd64/amazon-ssm-agent.deb
dpkg -i amazon-ssm-agent.deb
popd
systemctl enable amazon-ssm-agent
mkdir /LUSTRE
mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2 fs-b29d3c1b.efs.us-west-2.amazonaws.com:/ /LUSTRE
chmod -R gou+wrx /LUSTRE
INSTANCE_ID=$(curl -s http://169.254.169.254/latest/meta-data/instance-id)
PUBLIC_IP=$(curl -s http://169.254.169.254/latest/meta-data/public-ipv4)
PUBLIC_HOSTNAME=$(curl -s http://169.254.169.254/latest/meta-data/public-hostname)
echo "LUSTRE mount works in $PUBLIC_HOSTNAME!" > /LUSTRE/mount_test.txt
aws ec2 create-tags --resources $INSTANCE_ID --tag Key=Name,Value=conabio-node-$PUBLIC_IP --region=us-west-2
export DEBIAN_FRONTEND=noninteractive
apt-get install -q -y openssh-server gridengine-client gridengine-exec
service ssh start
echo "ec2-52-33-110-254.us-west-2.compute.amazonaws.com" > /var/lib/gridengine/default/common/act_qmaster
```

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/ilzbzt7a4cthda0/10_launch_configuration_nodos_user_data.png?dl=0" alt="launchnodos14" heigth="500" width="500">
</p>

Elegimos la opción Assign a public IP address to every instance:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/k2zubjnq7c6f89z/autoscaling_launch_16.png?dl=0" alt="launchnodos15" heigth="500" width="500">
</p>

Damos siguiente y dejamos el default en este paso:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/65kwn2z6sg15v8o/autoscaling_launch_17.png?dl=0" alt="autnodos16" heigth="500" width="500">
</p>

Elegimos el security group creado:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/bbvzljmmax2l55h/11_autoscaling_launch_security_group_nodos.png?dl=0" alt="launchnodos17" heigth="500" width="500">
</p>

Damos Review:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/b3v4e453vczldal/10_launch_config_nodos_review.png?dl=0" alt="launchnodos18" heigth="500" width="500">
</p>

Dar Create launch configuration y aparecerá la siguiente pantalla en la que elegimos la key pair y damos check en la caja:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/0353omid37mh2uk/10_launch_config_nodos_acknowledge.png?dl=0" alt="launchnodos19" heigth="500" width="500">
</p>

Esperamos:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/vj0aae7skguy5s3/autoscaling_launch_21.png?dl=0" alt="launchnodos20" heigth="500" width="500">
</p>

después de unos segundos aparecerá la pantalla de creación del Autoscaling Group:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/zvi0lkz3jsr1lbj/autoscaling_group_1.png?dl=0" alt="groupnodos1" heigth="500" width="500">
</p>

Llenamos las celdas con la siguiente información, queremos 3 instancias para los nodos trabajadores y queremos que se inicien las instancias en más de una subnet:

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

En el paso 4 llenamos las celdas con la siguiente información: **Key** es **Type** y **Value** es **Node**

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/7657vaqhnjbrz10/11_autoscaling_group_nodos_key_value.png?dl=0" alt="groupnodos5" heigth="500" width="500">
</p>

Damos Review:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/urwj05mjdjvln9l/autoscaling_group_6.png?dl=0" alt="groupnodos6" heigth="500" width="500">
</p>

Damos Create Auto Scaling group:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/rurbd4vq5jkw2r8/autoscaling_group_7.png?dl=0" alt="groupnodos7" heigth="500" width="500">
</p>

Y debemos obtener:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/fgl4k57nvistz8p/autoscaling_group_8.png?dl=0" alt="groupnodos8" heigth="500" width="500">
</p>

Damos Close y regresamos a la ventana del AutoScaling Group:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/z6xw70118ft05sg/autoscaling_group_9.png?dl=0" alt="groupnodos9" heigth="500" width="500">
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

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/ugq0n7w0uccr9i5/autoscaling_group_14.png?dl=0" alt="groupnodos14" heigth="500" width="500">
</p>

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/rkj6w41bdwmjij5/autoscaling_group_15.png?dl=0" alt="groupnodos15" heigth="500" width="500">
</p>

Si queremos hacer un login a esta instancia, recordamos la Ipv4 DNS pública:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/e2i5zk392cxqv3p/autoscaling_group_16.png?dl=0" alt="groupnodos16" heigth="500" width="500">
</p>

En una terminal de la máquina local nos dirigimos hacia la carpeta que contiene el archivo pem:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/fv7knkqy250ltfr/autoscaling_group_17.png?dl=0" alt="groupnodos17" heigth="500" width="500">
</p>

Ejecutamos los comandos:

```
$chmod 400 tutorial_key.pem
```

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/68t090e6bpeyt07/autoscaling_group_18.png?dl=0" alt="groupnodos18" heigth="500" width="500">
</p>

```
$ssh -i tutorial_key.pem ubuntu@ec2-52-38-139-96.us-west-2.compute.amazonaws.com
```

Damos yes

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/cvnhte36zb36xtz/11_autoscaling_nodos_login1.png?dl=0" alt="groupnodos19" heigth="500" width="500">
</p>

Y debemos obtener:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/zz3n7l9zar7ihtw/11_autoscaling_nodos_login2.png?dl=0" alt="groupnodos20" heigth="500" width="500">
</p>

Una vez en la instancia podemos ejecutar los siguientes comandos para verificar que la configuración está correcta:

```
$cat /var/lib/gridengine/default/common/act_qmaster
```
el cual debe de resultar en: **ec2-52-33-110-254.us-west-2.compute.amazonaws.com**

```
$sudo systemctl status amazon-ssm-agent
```

```
$ls -lh /LUSTRE/
```

## 13.2 Launch configuration para instancia master.

Elegimos Launch configurations en el servicio de EC2:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/t74qfpsvth4xfc9/autoscaling_launch_1.png?dl=0" alt="launchmaster1" heigth="500" width="500">
</p>

Elegimos Create launch configuration:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/0hr50678afthrv6/autoscaling_launch_2.png?dl=0" alt="launchmaster2" heigth="500" width="500">
</p>

Elegimos la AMI de Ubuntu 16.04:


<p align="center">
<img src="https://dl.dropboxusercontent.com/s/ffvas35f577xgnf/10_ubuntu_ami_aws.png?dl=0" alt="launchnodos11" heigth="500" width="500">
</p>

Para la instancia de master elegimos t2.micro:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/bmpcx872x7wwj7l/autoscaling_launch_4.png?dl=0" alt="launchmaster4" heigth="500" width="500">
</p>

Llenamos los campos siguientes con la información:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/xp19p7azc8sgp5o/autoscaling_launch_5.png?dl=0" alt="launchmaster5" heigth="500" width="500">
</p>

En Advanced Details colocamos en el User data modificando el DNS de EFS **fs-b29d3c1b.efs.us-west-2.amazonaws.com**, la Allocation ID de la Elastic IP: **eipalloc-36c4160b**, se eligieron nodos con Key **Type** y Value **Node** y recordar que se encuentra en **us-west-2** y todos están en la región **us-west-2a** en lo siguiente:

```
#!/bin/bash
pushd /tmp
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
# Adding docker repository.
add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
apt-get update
apt-cache policy docker-ce
apt-get install -y docker-ce awscli nfs-common openssh-server openjdk-8-jre xsltproc apache2 git htop
service docker start
service ssh start
wget https://s3.amazonaws.com/ec2-downloads-windows/SSMAgent/latest/debian_amd64/amazon-ssm-agent.deb
dpkg -i amazon-ssm-agent.deb
popd
systemctl enable amazon-ssm-agent
INSTANCE_ID=$(curl -s http://169.254.169.254/latest/meta-data/instance-id)
aws ec2 associate-address --instance-id $INSTANCE_ID --allocation-id eipalloc-36c4160b --region us-west-2
mkdir /LUSTRE
mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2 fs-b29d3c1b.efs.us-west-2.amazonaws.com:/ /LUSTRE
chmod -R gou+wrx /LUSTRE
echo "LUSTRE mount works in $INSTANCE_ID!" > /LUSTRE/mount_test.txt
mkdir -p /var/run/sshd
echo 'root:madmex' | chpasswd
sed -i 's/PermitRootLogin without-password/PermitRootLogin yes/' /etc/ssh/sshd_config

echo "<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/
    ErrorLog ${APACHE_LOG_DIR}/error.log
    # Possible values include: debug, info, notice, warn, error, crit,
    # alert, emerg.
    LogLevel warn
    CustomLog ${APACHE_LOG_DIR}/access.log combined
    <Directory /var/www/qstat>
            Options +ExecCGI
            AddHandler cgi-script .cgi
               DirectoryIndex qstat.cgi
    </Directory>
</VirtualHost>
# vim: syntax=apache ts=4 sw=4 sts=4 sr noet" > /etc/apache2/sites-available/000-default.conf

git clone https://github.com/styv/webqstat.git /var/www/qstat
sed -i '/tools/s/./#./' /var/www/qstat/config.sh
a2enmod cgid
service apache2 start
service ssh start
PUBLIC_IP=$(curl -s http://169.254.169.254/latest/meta-data/public-ipv4)
PUBLIC_HOSTNAME=$(curl -s http://169.254.169.254/latest/meta-data/public-hostname)
aws ec2 create-tags --resources $INSTANCE_ID --tag Key=Name,Value=conabio-master-$PUBLIC_IP --region=us-west-2
#install gridengine
export DEBIAN_FRONTEND=noninteractive
apt-get install -q -y gridengine-client gridengine-exec gridengine-master
/etc/init.d/gridengine-master restart
service apache2 restart
qconf -as $HOSTNAME
qconf -am ubuntu

#this needs to be executed for registering nodes:
echo -e "group_name @allhosts\nhostlist NONE" > /LUSTRE/host_group_sge.txt
qconf -Ahgrp /LUSTRE/host_group_sge.txt
echo -e "qname                 miqueue.q\nhostlist              NONE\nseq_no                0\nload_thresholds       np_load_avg=1.75\nsuspend_thresholds    NONE\nnsuspend              1\nsuspend_interval      00:05:00\npriority              0\nmin_cpu_interval      00:05:00\nprocessors            UNDEFINED\nqtype                 BATCH INTERACTIVE\nckpt_list             NONE\npe_list               make\nrerun                 FALSE\nslots                 1\ntmpdir                /tmp\nshell                 /bin/csh\nprolog                NONE\nepilog                NONE\nshell_start_mode      posix_compliant\nstarter_method        NONE\nsuspend_method        NONE\nresume_method         NONE\nterminate_method      NONE\nnotify                00:00:60\nowner_list            NONE\nuser_lists            NONE\nxuser_lists           NONE\nsubordinate_list      NONE\ncomplex_values        NONE\nprojects              NONE\nxprojects             NONE\ncalendar              NONE\ninitial_state         default\ns_rt                  INFINITY\nh_rt                  INFINITY\ns_cpu                 INFINITY\nh_cpu                 INFINITY\ns_fsize               INFINITY\nh_fsize               INFINITY\ns_data                INFINITY\nh_data                INFINITY\ns_stack               INFINITY\nh_stack               INFINITY\ns_core                INFINITY\nh_core                INFINITY\ns_rss                 INFINITY\nh_rss                 INFINITY\ns_vmem                INFINITY\nh_vmem                INFINITY" > /LUSTRE/queue_name_sge.txt
qconf -Aq /LUSTRE/queue_name_sge.txt
qconf -aattr queue hostlist @allhosts miqueue.q
qconf -aattr queue slots "2" miqueue.q
aws ec2 describe-instances --region=us-west-2 --filter Name=tag:Type,Values=Node --query 'Reservations[].Instances[].PrivateDnsName' |grep compute| cut -d'"' -f2 > /LUSTRE/nodes.txt
/bin/sh -c 'for ip in $(cat /LUSTRE/nodes.txt);do qconf -as $ip;done'
/bin/sh -c 'for ip in $(cat /LUSTRE/nodes.txt);do echo "hostname $ip \nload_scaling NONE\ncomplex_values NONE\nuser_lists NONE \nxuser_lists NONE\nprojects NONE\nxprojects NONE\nusage_scaling NONE\nreport_variables NONE " > /LUSTRE/ips_nodos_format_sge.txt; qconf -Ae /LUSTRE/ips_nodos_format_sge.txt ; qconf -aattr hostgroup hostlist $ip @allhosts ;done'
```

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/61ztk2xhi5xmoyq/12_launch_configuration_master_user_data.png?dl=0" alt="launchmaster6" heigth="500" width="500">
</p>

Elegimos Assign a public IP address to every instance:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/vvklj4abvbm5ldq/autoscaling_launch_7.png?dl=0" alt="launchmaster7" heigth="500" width="500">
</p>

Elegimos el default:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/5fik1n91jndh5m4/autoscaling_launch_8.png?dl=0" alt="launchmaster8" heigth="500" width="500">
</p>

Seleccionamos el security group creado:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/8d7laqs26t37q5h/12_autoscaling_launch_security_group_master.png?dl=0" alt="launchmaster9" heigth="500" width="500">
</p>

Dar en Review:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/ovkm0n46uj6vmo0/12_launch_config_master_review.png?dl=0" alt="launchmaster10" heigth="500" width="500">
</p>

Al dar en Create launch configuration aparecerá la siguiente pantalla en la que elegimos el key-pair y damos check en la caja:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/9a1pjescvb4dj7v/12_launch_config_master_acknowledge.png?dl=0" alt="launchmaster11" heigth="500" width="500">
</p>

Damos en Create Autoscaling Group using this launch configuration:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/1flx7nij39ajrdz/autoscaling_launch_12.png?dl=0" alt="launchmaster11" heigth="500" width="500">
</p>

y llenamos los campos con lo siguiente, escribimos que deseamos iniciar con una instancia:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/920tkbexootko31/autoscaling_group_13.png?dl=0" alt="groupmaster1" heigth="500" width="500">
</p>

Para los pasos 2 y 3 seleccionamos el default:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/jxgjz19df42wgue/autoscaling_group_14.png?dl=0" alt="groupmaster2" heigth="500" width="500">
</p>


<p align="center">
<img src="https://dl.dropboxusercontent.com/s/m80f4dbrzonpp8p/autoscaling_group_15.png?dl=0" alt="groupmaster3" heigth="500" width="500">
</p>


En el cuarto paso llenamos los campos como sigue:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/rktkm52jl4c0h81/13_autoscaling_group_master_key_value.png?dl=0" alt="groupmaster4" heigth="500" width="500">
</p>

Damos Review:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/38thlu3f5ck618b/autoscaling_group_17.png?dl=0" alt="groupmaster5" heigth="500" width="500">
</p>

Seleccionamos Create Auto Scaling group y aparecerá la pantalla:


<p align="center">
<img src="https://dl.dropboxusercontent.com/s/4j1euvlwdaxcfht/autoscaling_group_19.png?dl=0" alt="groupmaster6" heigth="500" width="500">
</p>

Al dar Close aparecerá en la lista el autoscaling group creado:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/rwtbq5dhmmkk7e0/autoscaling_group_20.png?dl=0" alt="groupmaster7" heigth="500" width="500">
</p>

Seleccionamos Instances en el lado izquierdo:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/noyfvgrweznwr85/autoscaling_group_21.png?dl=0" alt="groupmaster8" heigth="500" width="500">
</p>

Observaremos la instancia master que deberá iniciarse por completo después de un tiempo y podemos ver algunas propiedades:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/yxfkydtswqpwqum/autoscaling_group_22.png?dl=0" alt="groupmaster9" heigth="500" width="500">
</p>

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/7imsf0l5psgyj1t/autoscaling_group_23.png?dl=0" alt="groupmaster10" heigth="500" width="500">
</p>


<p align="center">
<img src="https://dl.dropboxusercontent.com/s/fi03gppu4vr928n/autoscaling_group_24.png?dl=0" alt="groupmaster11" heigth="500" width="500">
</p>

# 14. Log in a instancia master.

Recordamos la Ipv4 public DNS del master:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/q16cfqilz2ozy6q/conf_sge_master_1.png?dl=0" alt="loginmaster1" heigth="500" width="500">
</p>

En la carpeta en la que tenemos el archivo con extensión pem en la terminal:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/89zdghkn5txjlpv/conf_sge_master_2.png?dl=0" alt="loginmaster2" heigth="500" width="500">
</p>

Ejecutamos el comando:

```
$ssh -i tutorial_key.pem ubuntu@ec2-52-33-110-254.us-west-2.compute.amazonaws.com
```

y damos yes.

En la instancia podemos ejecutar los siguientes comandos para verificar que todo está configurado de forma correcta:

```
$ls -lh /LUSTRE/
```

```
$cat /LUSTRE/nodes.txt
```

Podemos listar el bucket tutorial-s3-oregon de s3 (esto también es posible realizar en los nodos)

```
$aws s3 ls s3://tutorial-s3-oregon
```

Si vamos a la página  **http://ec2-52-33-110-254.us-west-2.compute.amazonaws.com:8083/qstat/** podemos ver el servicio web de gridengine:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/y53gupvvf7avcve/run_command_master_12.png?dl=0" alt="loginmaster32" heigth="500" width="500">
</p>

Seleccionar el Queue Overview para ver la queue creada en el momento del launch de la instancia master:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/eii3od5f28ns5hz/run_command_master_13.png?dl=0" alt="loginmaster33" heigth="500" width="500">
</p>

obsérvese que el state dice **au** de las tres instancias.


# 14. Log in a instancia master.

Recordamos la Ipv4 public DNS del master:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/q16cfqilz2ozy6q/conf_sge_master_1.png?dl=0" alt="loginmaster1" heigth="500" width="500">
</p>

En la carpeta en la que tenemos el archivo con extensión pem en la terminal:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/89zdghkn5txjlpv/conf_sge_master_2.png?dl=0" alt="loginmaster2" heigth="500" width="500">
</p>

Ejecutamos el comando:

```
$ssh -i tutorial_key.pem ubuntu@ec2-52-33-110-254.us-west-2.compute.amazonaws.com
```

y damos yes.

En la instancia podemos ejecutar los siguientes comandos para verificar que todo está configurado de forma correcta:

```
$ls -lh /LUSTRE/
```

```
$cat /LUSTRE/nodes.txt
```



Podemos listar el bucket tutorial-s3-oregon de s3 (esto también es posible realizar en los nodos)

```
$aws s3 ls s3://tutorial-s3-oregon
```

Si vamos a la página  **http://ec2-52-33-110-254.us-west-2.compute.amazonaws.com:8083/qstat/** podemos ver el servicio web de gridengine:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/y53gupvvf7avcve/run_command_master_12.png?dl=0" alt="loginmaster32" heigth="500" width="500">
</p>

Seleccionar el Queue Overview para ver la queue creada en el momento del launch de la instancia master:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/eii3od5f28ns5hz/run_command_master_13.png?dl=0" alt="loginmaster33" heigth="500" width="500">
</p>

obsérvese que el state dice **au** de las tres instancias.

# 15. Run Command en nodos.

En el servicio de EC2 elegimos Run Command:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/illnn8zm4kqo6hj/run_cmd_nodos_1.png?dl=0" alt="cmdnodos1" heigth="500" width="500">
</p>

Elegimos la opción de AWS-RunShellScript:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/ilmlo80rgd0h9la/run_cmd_nodos_2.png?dl=0" alt="cmdnodos2" heigth="500" width="500">
</p>

Seleccionamos Specifying a Tag en Select Targets by:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/m964q9mn1y2mfel/run_cmd_nodos_3.png?dl=0" alt="cmdnodos3" heigth="500" width="500">
</p>

Llenamos los campos con la siguiente configuración y en el campo de Commands con el comando:

```
sudo /etc/init.d/gridengine-exec restart
```

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/5a68kzwawx8jajb/14_run_command_nodos_1.png?dl=0" alt="cmdnodos4" heigth="500" width="500">
</p>


<p align="center">
<img src="https://dl.dropboxusercontent.com/s/dhqg01wnbnwihig/14_run_command_nodos_2.png?dl=0" alt="cmdnodos5" heigth="500" width="500">
</p>

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/1q41tsg9l0octzp/14_run_command_nodos_3.png?dl=0" alt="cmdnodos6" heigth="500" width="500">
</p>

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/p4ey8haeuod5041/run_cmd_nodos_7.png?dl=0" alt="cmdnodos7" heigth="500" width="500">
</p>

Damos Run y obtendremos:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/3nzp3khl1rklill/run_cmd_nodos_8.png?dl=0" alt="cmdnodos8" heigth="500" width="500">
</p>

Seleccionamos View result y debe de decir Success:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/4rqbmc4nlrach2b/run_cmd_nodos_10.png?dl=0" alt="cmdnodos9" heigth="500" width="500">
</p>

Podemos seleccionar Output y View Output:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/0cl2bxael8hljfm/run_cmd_nodos_11.png?dl=0" alt="cmdnodos10" heigth="500" width="500">
</p>

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/sy34csdx92ojqz9/run_cmd_nodos_12.png?dl=0" alt="cmdnodos11" heigth="500" width="500">
</p>

Y en el View Output:


<p align="center">
<img src="https://dl.dropboxusercontent.com/s/m8g7wtd875tkbi2/run_cmd_nodos_13.png?dl=0" alt="cmdnodos12" heigth="500" width="500">
</p>


Ir a la página **http://ec2-52-33-110-254.us-west-2.compute.amazonaws.com:8083/qstat/qstat.cgi** y observar que el state **au** no está:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/1tl6z1dq0hgu4ll/run_cmd_nodos_14.png?dl=0" alt="cmdnodos13" heigth="500" width="500">
</p>

# 16. Prueba de lanzamiento.

En instancia master ejecutar los siguientes comandos:

```
$cd /LUSTRE/
```


si no está instalado, ejecutar:

```
$apt-get install nano
```

```
$nano ejecuta.sh
```

Escribir lo siguiente en la pantalla que se abre al ejecutar nano:

```
#!/bin/bash
#execute like:
#qsub -l h=nodo1.conabio.gob.mx -cwd -S /bin/bash ejecuta.sh
echo 'hola_mundo!' > /LUSTRE/file_prueba_ejecuta.sh.txt
echo $HOSTNAME >> /LUSTRE/file_prueba_ejecuta.sh.txt
```

Dar ctrl+x, y, enter.

Revisar la ip de los nodos:

```
$cat /LUSTRE/nodes.txt
```

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/e3qeggwjw67fwho/prueba_lanza_7.png?dl=0" alt="prueba5" heigth="500" width="500">
</p>

Seleccionar alguna ip que aparece y ejecutar:

```
$qsub -l h=ip-10-0-0-107.us-west-2.compute.internal -cwd -S /bin/bash ejecuta.sh
```

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/pviba3fqqgl8ia7/prueba_lanza_8.png?dl=0" alt="prueba6" heigth="500" width="500">
</p>

Ir a la página: **http://ec2-52-33-110-254.us-west-2.compute.amazonaws.com:8083/qstat/qstat.cgi** y ver el estado de los jobs lanzados:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/jmmyelgh15ldw2q/prueba_lanza_9.png?dl=0" alt="prueba7" heigth="500" width="500">
</p>

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/4gwvpu7nq4ug91l/prueba_lanza_10.png?dl=0" alt="prueba8" heigth="500" width="500">
</p>

En master ejecutamos:

```
$ls -lh
```

y debe de estar el file_prueba_ejecuta.sh.txt

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/orkezmsrgct5v55/prueba_lanza_11.png?dl=0" alt="prueba9" heigth="500" width="500">
</p>

ejecutamos para ver el contenido del archivo:

```
$cat file_prueba_ejecuta.sh.txt
```

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/a7on2guelm26i7e/prueba_lanza_12.png?dl=0" alt="prueba10" heigth="500" width="500">
</p>


# 17. Poner un archivo en s3.

En la máquina local entramos a alguno de los nodos al ejecutar:

```
$ssh -i tutorial_key.pem ubuntu@ec2-34-210-151-211.us-west-2.compute.amazonaws.com
```

Ejecutamos:

```
$nano hola_desde_nodo.txt
```


Escribimos en la pantalla que aparece al ejecutar nano: 

```
hola desde nodo ec2-34-210-151-211.us-west-2.compute.amazonaws.com
```
<p align="center">
<img src="https://dl.dropboxusercontent.com/s/1bma10nwsw4d34l/escribe_s3_4.png?dl=0" alt="s3put4" heigth="500" width="500">
</p>

Tecleamos ctrl+x, y, enter:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/39hwn6yunv3l3jc/escribe_s3_5.png?dl=0" alt="s3put5" heigth="500" width="500">
</p>

Ejecutamos:

```
$aws s3 cp hola_desde_nodo.txt s3://tutorial-s3-oregon --storage-class REDUCED_REDUNDANCY --region us-west-2
```

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/tjj59huqu6akr9o/escribe_s3_7.png?dl=0" alt="s3put7" heigth="500" width="500">
</p>

Podemos ir al servicio S3 de la consola de AWS para revisar el upload:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/30ai9xqp2to0v3h/escribe_s3_8.png?dl=0" alt="s3put8" heigth="500" width="500">
</p>

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/3ew2zirpbhbxnsj/escribe_s3_9.png?dl=0" alt="s3put9" heigth="500" width="500">
</p>

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/6bj4br0hf343zsg/escribe_s3_10.png?dl=0" alt="s3put10" heigth="500" width="500">
</p>

Podemos hacer lo mismo para la instancia de master, en la máquina local ejecutamos:

```
$ssh -i tutorial_key.pem ubuntu@ec2-52-33-110-254.us-west-2.compute.amazonaws.com
```

En la instancia de master hacemos:

```
$nano hola_desde_master.txt
```

Escribimos lo siguiente, tecleamos ctrl+x, y, enter: 

```
hola desde master ec2-52-33-110-254.us-west-2.compute.amazonaws.com
```

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/iskeu10ftwftg1x/escribe_s3_13.png?dl=0" alt="s3put13" heigth="500" width="500">
</p>

Ejecutamos:

```
$aws s3 cp hola_desde_master.txt s3://tutorial-s3-oregon --storage-class REDUCED_REDUNDANCY --region us-west-2
```

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/medn9s8uyjpas6m/escribe_s3_15.png?dl=0" alt="s3put14" heigth="500" width="500">
</p>

Podemos ir al servicio S3 de la consola de AWS y verificar el upload:

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/pr3semkl85uewk2/escribe_s3_16.png?dl=0" alt="s3put15" heigth="500" width="500">
</p>

<p align="center">
<img src="https://dl.dropboxusercontent.com/s/nc5y80l7mnp3hqt/escribe_s3_17.png?dl=0" alt="s3put16" heigth="500" width="500">
</p>






