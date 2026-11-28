# Actividad: Ciclo de vida de un bucket en S3

## Objetivo

Crear un bucket, subir, consultar, modificar y compartir objetos desde la AWS CLI, y protegerlo con una política de menor privilegio.

- **Bucket utilizado:** `practica-juan-2708`
- **Usuario de menor privilegio:** `lector-s3-juan`
- **Región:** `us-east-1`

---

## Parte 1: Crear

### Pasos 2 y 3 — Listar buckets y consultar la región

Se creó el bucket `practica-juan-2708`, se listaron los buckets de la cuenta y se consultó su región (`LocationConstraint: null` equivale a `us-east-1`):

```bash
aws s3api list-buckets --max-buckets 100
aws s3api get-bucket-location --bucket practica-juan-2708
```

![Listado de buckets de la cuenta](img/Captura%20de%20pantalla%202026-11-24%20202057.png)

![Consulta de la región del bucket](img/Captura%20de%20pantalla%202026-11-24%20202041.png)

---

## Parte 2: Subir

### Paso 7 — Listar el contenido del bucket con tamaños legibles y total

Se subieron los archivos `notas.txt`, `tareas.txt` y `secreto.txt` al bucket y se listó el contenido con `--recursive --human-readable --summarize` (3 objetos, 167 Bytes en total):

```bash
aws s3 ls s3://practica-juan-2708/ --recursive --human-readable --summarize
```

![Listado de objetos en el bucket](img/Captura%20de%20pantalla%202026-11-25%20095937.png)

---

## Parte 3: Consultar y descargar

### Consulta de metadatos del objeto sin descargarlo

Se consultaron los metadatos de un objeto en el bucket mediante `head-object`:

```bash
aws s3api head-object --bucket practica-juan-2708 --key notas.txt
```

![Metadatos del objeto notas.txt](img/Captura%20de%20pantalla%202026-11-25%20101552.png)

---

## Parte 4: Editar

### Paso 13 — Mostrar el contenido de `notas.txt` desde el bucket tras sobrescribirlo

Se agregó una segunda línea al archivo `notas.txt` local, se volvió a subir sobrescribiendo el objeto en S3 y se verificó su contenido directamente desde el bucket:

```bash
aws s3 cp s3://practica-juan-2708/notas.txt -
```

![Contenido actualizado de notas.txt en S3](img/Captura%20de%20pantalla%202026-11-25%20145432.png)

---

## Parte 5: Compartir sin hacerlo público

### Pasos 15 y 16 — Enlace temporal (presigned URL) de 60 segundos

1. **Antes de expirar:** El enlace temporal permitió visualizar `notas.txt` en el navegador manteniendo el bucket privado.

![Enlace temporal funcionando antes de expirar](img/Captura%20de%20pantalla%202026-11-25%20103954.png)

2. **Después de expirar (Paso 16):** Pasados los 60 segundos, S3 rechazó la solicitud devolviendo `AccessDenied` (`Request has expired`).

![Enlace temporal expirado con error AccessDenied](img/Captura%20de%20pantalla%202026-11-25%20104046.png)

---

## Parte 6: Menor privilegio

Se creó el usuario `lector-s3-juan` con la política en línea `leer-objetos` que únicamente permite la acción `s3:GetObject` sobre `arn:aws:s3:::practica-juan-2708/*`.

### Paso 21 — Leer `notas.txt` con el perfil `lector-s3`

La lectura del objeto funciona porque `s3:GetObject` está permitido en la política:

```bash
aws s3 cp s3://practica-juan-2708/notas.txt -
```

![Lectura de notas.txt permitida](img/Captura%20de%20pantalla%202026-11-25%20145432.png)

### Paso 22 — Intentar listar el contenido del bucket (`AccessDenied`)

Al intentar listar el bucket, AWS devuelve `AccessDenied` porque el usuario no tiene el permiso `s3:ListBucket`:

```bash
aws s3 ls s3://practica-juan-2708
```

![Error AccessDenied al intentar listar el bucket](img/Captura%20de%20pantalla%202026-11-25%20145543.png)

### Paso 23 — Intentar eliminar objetos del bucket (`AccessDenied`)

Al intentar eliminar en el bucket sin permisos suficientes, la operación es denegada con `AccessDenied`:

```bash
aws s3 rm s3://practica-juan-2708
```

![Error AccessDenied al intentar eliminar](img/Captura%20de%20pantalla%202026-11-25%20145639.png)

---

## Parte 7: Eliminar

### Paso 24 — Intentar borrar el bucket sin vaciarlo

Al intentar eliminar el bucket mientras aún contiene objetos, S3 devuelve el error `BucketNotEmpty`:

```bash
aws s3 rb s3://practica-juan-2708
```

![Error BucketNotEmpty al intentar borrar el bucket con objetos](img/Captura%20de%20pantalla%202026-11-25%20150818.png)

### Paso 29 — Confirmar limpieza total de recursos y perfiles

Tras vaciar y eliminar el bucket, eliminar la llave de acceso, la política en línea, el usuario `lector-s3-juan` y el perfil `lector-s3`, se confirmó que no quedaron recursos de la práctica:

```bash
aws configure list-profiles
aws iam list-users
aws s3 ls
```

![Confirmación de eliminación de perfiles, usuario y bucket](img/Captura%20de%20pantalla%202026-11-25%20154657.png)

---

## Preguntas de reflexión

1. ¿Por qué el nombre de tu bucket tuvo que ser distinto al de tus compañeros si cada uno tiene su propia cuenta?
* R: Porque en Amazon S3 los nombres de los buckets estan en un espacio de nombres global compartido entre todas las cuentas regiones de AWS.

2. El usuario del paso 21 pudo leer un archivo, pero en el paso 22 no pudo ver la lista. ¿Qué acción le faltaba en la política?
* R: Porque en Amazon S3 leer un objeto y listar el contenido de un bucket son permisos independientes que aplican a recursos distintos.

3. En la política, ¿qué significa el `/*` al final del `Resource`? ¿Qué pasaría si se quitara?
* R: El /* al final del Resource (arn:aws:s3:::practica-juan-2708/*) significa que el permiso aplica a todos los objetos dentro del bucket, y no al bucket en sí. Si se quitara y quedara sin eso, el recurso apuntaria unicamente al contenedor del bucket; y como s3:GetObjet es una acción a nivel de objeto, el usuario perderia permisos para leer los objetos o archivos.

4. ¿En qué se diferencia compartir un archivo con un enlace temporal de hacer público el bucket?
* R: Compartir un archivo con un enlace temporal (*presigned URL*) concede acceso **únicamente a ese objeto específico y por un tiempo limitado** mediante una firma temporal, manteniendo el bucket y todos los demás archivos completamente privados. En cambio, hacer público el bucket expone de forma permanente y sin autenticación el acceso desde internet, eliminando el control de expiración y aumentando el riesgo de exponer información sensible.

5. Según el modelo de responsabilidad compartida, si alguien deja un bucket público con datos de clientes, ¿de quién es la responsabilidad?
* R: La responsabilidad es **del cliente** (seguridad *en* la nube). AWS garantiza la seguridad *de* la nube (la infraestructura física, el almacenamiento y el servicio S3), pero el cliente es quien gestiona sus datos y la configuración de acceso, permisos, políticas y cifrado; por lo tanto, dejar un bucket público por una configuración incorrecta recae completamente bajo la responsabilidad del cliente.