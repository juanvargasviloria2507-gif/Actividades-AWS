# Actividad: tu primer servidor en EC2

## Objetivo

Lanzar una instancia EC2 con un servidor web, protegerla con un security group y comprobar que usa un rol de IAM para leer un bucket sin tener llaves guardadas.

- **Instancia EC2:** `i-0385e1be1e7e06890`
- **Security Group:** `sg-066df2cacc60388e0`
- **Rol / Perfil de instancia:** `ec2-lector-s3`
- **Bucket S3:** `reportes-juan-2708`
- **Llave SSH:** `juan.pem`

---

## Parte 3: Security group

### Paso 12 — Mostrar las reglas del security group

Se creó el security group `sg-066df2cacc60388e0`, se habilitó el puerto `80` (HTTP) desde cualquier origen (`0.0.0.0/0`) y el puerto `22` (SSH) únicamente desde la IP pública local (`186.169.191.189/32`), verificando las reglas con:

```bash
aws ec2 describe-security-groups --group-ids sg-066df2cacc60388e0 --query "SecurityGroups[].IpPermissions[].[FromPort,IpRanges[0].CidrIp]" --output table
```

![Reglas del security group](img/Captura%20de%20pantalla%202026-12-04%20174921.png)

---

## Parte 4: Lanzar la instancia

### Contenido de `inicio.sh`

Script de *User Data* utilizado para instalar Apache (`httpd`), habilitar el servicio y publicar la página HTML inicial:

```bash
#!/bin/bash
dnf update -y
dnf install -y httpd
systemctl start httpd
systemctl enable httpd
echo "<h1>Hola desde mi instancia EC2</h1>" > /var/www/html/index.html
```

### Paso 16 — Consultar la IP pública de la instancia

Una vez lanzada la instancia `i-0385e1be1e7e06890` en estado `running`, se consultó su dirección IP pública inicial (`18.226.180.124`):

```bash
aws ec2 describe-instances --instance-ids i-0385e1be1e7e06890 --query "Reservations[0].Instances[0].PublicIpAddress" --output text
```

![IP pública inicial de la instancia](img/Captura%20de%20pantalla%202026-12-04%20175053.png)

---

## Parte 5: Probar el servidor web

### Paso 17 — Abrir el sitio en el navegador

Al acceder a `http://18.226.180.124` desde el navegador, el servidor web respondió mostrando el mensaje configurado en `index.html`:

![Página web cargada en el navegador](img/WhatsApp%20Image%202026-12-04%20at%205.54.33%20PM.jpeg)

### Paso 18 — Petición desde la terminal con `curl`

Se realizó la misma verificación desde la terminal mediante `curl`, obteniendo el HTML generado por `inicio.sh`:

```bash
curl http://18.226.180.124
```

![Respuesta HTTP con curl](img/Captura%20de%20pantalla%202026-12-04%20175245.png)

---

## Parte 6: Entrar y probar el rol

### Paso 19 — Conexión por SSH

Se estableció conexión segura con la instancia usando la llave privada `juan.pem` y el usuario `ec2-user` de Amazon Linux 2023:

```bash
ssh -i juan.pem ec2-user@18.225.76.223
```

![Conexión SSH a la instancia Amazon Linux 2023](img/Captura%20de%20pantalla%202026-12-04%20175536.png)

### Paso 20 — Verificar identidad dentro de la instancia

Sin haber ejecutado `aws configure`, se consultó la identidad activa dentro de la instancia, confirmando que asume el rol `ec2-lector-s3` (`arn:aws:sts::696718015254:assumed-role/ec2-lector-s3/i-0385e1be1e7e06890`):

```bash
aws sts get-caller-identity
```

![Identidad del rol asumido por la instancia](img/Captura%20de%20pantalla%202026-12-04%20175611.png)

### Paso 21 — Leer `reporte.txt` desde el bucket S3

Gracias al permiso `s3:GetObject` del rol `ec2-lector-s3`, la instancia pudo leer el contenido de `reporte.txt` en `s3://reportes-juan-2708/`:

```bash
aws s3 cp s3://reportes-juan-2708/reporte.txt -
```

![Lectura de reporte.txt desde S3](img/Captura%20de%20pantalla%202026-12-04%20175757.png)

### Paso 23 — Intentar listar los usuarios de IAM (`AccessDenied`)

Al intentar listar los usuarios de IAM (al igual que al intentar listar el contenido del bucket en el paso 22), AWS bloqueó la solicitud con `AccessDenied` porque ninguna política asociada al rol autoriza la acción `iam:ListUsers`:

```bash
aws iam list-users
```

![Error AccessDenied al intentar listar usuarios de IAM](img/Captura%20de%20pantalla%202026-12-04%20180153.png)

---

## Parte 7: Estados de la instancia

### Pasos 26 y 27 — Consultar la nueva IP pública tras apagar y encender

Después de detener la instancia (`stopped`) y volverla a encender (`running`), se consultó nuevamente su IP pública y se comprobó que cambió de `18.226.180.124` a `3.137.218.164`:

```bash
aws ec2 describe-instances --instance-ids i-0385e1be1e7e06890 --query "Reservations[0].Instances[0].PublicIpAddress" --output text
```

![Nueva IP pública después de reiniciar la instancia](img/Captura%20de%20pantalla%202026-12-04%20180324.png)

---

## Parte 8: Eliminar

### Terminación de la instancia y limpieza de recursos

Se terminó la instancia `i-0385e1be1e7e06890` y se verificó que su estado final fuera `terminated`, para posteriormente eliminar el security group, el par de llaves (en AWS y el archivo `.pem` local) y los recursos de la práctica de roles:

```bash
aws ec2 describe-instances --instance-ids i-0385e1be1e7e06890 --query "Reservations[0].Instances[0].State.Name" --output text
```

![Confirmación de estado terminated de la instancia](img/Captura%20de%20pantalla%202026-12-04%20180453.png)

---

## Preguntas de reflexión

1. **En el paso 20, la instancia responde con un rol y no con un usuario. ¿De dónde sacó esas credenciales si nunca corriste `aws configure`?**

* **R:** Las obtuvo automáticamente del **Servicio de Metadatos de la Instancia (IMDS)** de EC2 (`169.254.169.254`). Como la instancia se lanzó con el perfil de instancia `ec2-lector-s3`, AWS solicita credenciales temporales a STS y las expone al SDK/CLI dentro de la máquina sin necesidad de guardar llaves permanentes en disco.

2. **¿Por qué el puerto 80 puede estar abierto a todo internet y el 22 no?**

* **R:** Porque el **puerto 80 (HTTP)** está destinado a servir la página web pública para cualquier visitante en internet. En cambio, el **puerto 22 (SSH)** da acceso administrativo directo a la terminal del servidor; dejarlo abierto a `0.0.0.0/0` expondría la instancia a ataques automatizados de fuerza bruta desde cualquier parte del mundo, por lo que debe restringirse únicamente a la IP de confianza (`/32`).

3. **La instancia pudo leer `reporte.txt` pero no listar el bucket. ¿Dónde se decidió eso?**

* **R:** Se decidió en la **política de permisos (`permisos.json`)** adjunta al rol `ec2-lector-s3` (creada en la actividad `04-ROLES`). Esa política únicamente autoriza la acción `s3:GetObject` sobre los objetos (`arn:aws:s3:::reportes-juan-2708/*`), sin incluir `s3:ListBucket` ni permisos sobre IAM, por lo que AWS aplica *Default Deny* al intentar listar el bucket o los usuarios.

4. **¿Por qué cambió la IP pública al apagar y encender? ¿Qué problema traería eso en un sitio web real?**

* **R:** Porque las IP públicas asignadas por defecto en EC2 son **dinámicas y efímeras**: al detener (*stop*) la instancia, la IP vuelve al pool de direcciones de AWS y al encenderla de nuevo se le asigna otra distinta. En un sitio web real esto rompería los registros DNS del dominio, dejaría de funcionar el acceso para los usuarios cada vez que se reinicie el servidor y obligaría a actualizar manualmente la IP (problema que se resuelve usando una **Elastic IP** o un **Load Balancer**).

5. **EC2 es infraestructura como servicio (IaaS). En esta práctica, ¿qué fue responsabilidad tuya y qué fue responsabilidad de AWS?**

* **R:** **AWS** se encargó de la infraestructura física (servidores, red, energía, centros de datos), la virtualización, la asignación de IP y la entrega segura de credenciales del rol. **Yo** fui responsable de elegir la AMI y el tipo de instancia, configurar el security group (puertos y orígenes), gestionar la llave SSH, instalar y configurar el servidor web (`httpd` en `inicio.sh`), administrar el sistema operativo y apagar/eliminar los recursos al finalizar.

6. **Para tener este mismo servidor en una oficina, sin la nube, ¿qué habrías tenido que comprar y configurar?**

* **R:** Habría tenido que comprar el hardware físico (servidor, discos, RAM, UPS), contratar un enlace de internet empresarial con IP pública fija, configurar router y firewall para abrir y redirigir los puertos 80 y 22, preparar un espacio con refrigeración y energía constante, instalar desde cero el sistema operativo Linux, montar el servidor web y encargarse manualmente de todo el mantenimiento y reemplazo de piezas ante fallos.
