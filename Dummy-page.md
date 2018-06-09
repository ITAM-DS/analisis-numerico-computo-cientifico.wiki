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






