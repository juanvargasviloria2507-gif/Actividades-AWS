# Actividad: un rol para tu instancia EC2

## Objetivos alcanzados

Crear un rol de IAM con menor privilegio y dejarlo listo dentro de un perfil de instancia, para usarlo en la práctica de EC2.

---

## Parte 3: Crear el rol

### Paso 7

Se intentó crear el rol `ec2-lector-s3` sin indicar la política de confianza, obteniendo el error de validación `ParamValidation` porque `--assume-role-policy-document` es obligatorio:

```bash
aws iam create-role --role-name ec2-lector-s3
```

![Error al crear el rol sin política de confianza](img/Captura%20de%20pantalla%202026-11-25%20200331.png)

### Paso 9

Se creó correctamente el rol `ec2-lector-s3` usando el archivo `confianza.json` (ARN: `arn:aws:iam::000000000000:role/ec2-lector-s3`):

```bash
aws iam create-role --role-name ec2-lector-s3 --assume-role-policy-document file://confianza.json
```

![Creación correcta del rol ec2-lector-s3](img/Captura%20de%20pantalla%202026-11-25%20201053.png)

---

## Parte 4: Dar permisos

### Paso 13

Se agregó la política en línea `leer-reportes` a partir de `permisos.json` y se listaron las políticas en línea del rol para confirmar su asignación:

```bash
aws iam list-role-policies --role-name ec2-lector-s3
```

![Listado de políticas en línea del rol](img/Captura%20de%20pantalla%202026-11-25%20201701.png)

---

## Parte 5: Editar

### Paso 16

Se agregó la descripción `"Rol para que EC2 lea reportes"` y la etiqueta `semana: 1` al rol, y se consultó su configuración completa para verificar los cambios:

```bash
aws iam get-role --role-name ec2-lector-s3
```

![Consulta del rol con descripción y etiquetas](img/Captura%20de%20pantalla%202026-11-25%20202401.png)

---

## Parte 6: Perfil de instancia

### Paso 19

Se creó el perfil de instancia `ec2-lector-s3`, se agregó el rol dentro del perfil y se consultó el perfil para confirmar que contiene el rol:

```bash
aws iam get-instance-profile --instance-profile-name ec2-lector-s3
```

![Verificación del perfil de instancia con el rol asociado](img/Captura%20de%20pantalla%202026-11-25%20202824.png)

---

## Parte 7: Comprobar las reglas de IAM

### Paso 20

Se intentó eliminar el rol directamente con `aws iam delete-role`, obteniendo el error `DeleteConflict` porque el rol sigue asociado a un perfil de instancia:

```bash
aws iam delete-role --role-name ec2-lector-s3
```

![Error DeleteConflict al intentar borrar el rol](img/Captura%20de%20pantalla%202026-11-25%20203101.png)

---

### Preguntas de reflexión

1. **¿Qué diferencia hay entre la política de confianza y la política de permisos? ¿Qué pasaría si el rol tuviera solo una de las dos?**

* **R:** La **política de confianza** (*Trust Policy*) define **quién** puede asumir el rol (en este caso, el servicio `ec2.amazonaws.com` mediante la acción `sts:AssumeRole`). En cambio, la **política de permisos** (*Permissions Policy*) define **qué acciones y sobre qué recursos** puede ejecutar quien haya asumido el rol (en este caso, `s3:GetObject` sobre los objetos del bucket). Si el rol tuviera **solo política de confianza**, la instancia podría asumirlo, pero por *Default Deny* no tendría permiso para realizar ninguna operación. Si tuviera **solo política de permisos** (sin política de confianza, lo cual IAM tampoco permite al crear el rol), ninguna entidad o servicio podría asumir el rol y sus permisos nunca podrían usarse.

2. **¿Por qué es más seguro que la instancia use un rol en vez de guardar una llave de acceso con `aws configure`?**

* **R:** Porque al usar un rol de IAM la instancia recibe **credenciales temporales** que AWS entrega y rota automáticamente mediante el servicio de metadatos de la instancia, sin guardar llaves permanentes (`Access Key` / `Secret Access Key`) en el sistema de archivos. Si la instancia llegara a verse comprometida, no habría credenciales estáticas expuestas que un atacante pudiera copiar y reutilizar indefinidamente desde otro lugar.

3. **Con la política `leer-reportes`, ¿la instancia podrá listar el contenido del bucket? ¿Y borrar `reporte.txt`? Explica por qué.**

* **R:** **No** podrá hacer ninguna de las dos acciones. La política `leer-reportes` aplica el principio de menor privilegio y únicamente autoriza la acción `s3:GetObject` sobre los objetos del bucket (`arn:aws:s3:::reportes-<tu-nombre>-<número>/*`). Para listar el contenido del bucket se requiere el permiso `s3:ListBucket` (sobre el ARN del bucket) y para borrar un archivo se requiere `s3:DeleteObject`. Como ninguna de esas dos acciones está permitida explícitamente, AWS las bloquea por *Default Deny*.

4. **En el error del paso 20, ¿qué le falta por hacer antes de poder borrar el rol?**

* **R:** Como indica el mensaje `DeleteConflict: Cannot delete entity, must remove roles from instance profile first`, primero es necesario **sacar el rol del perfil de instancia** (`aws iam remove-role-from-instance-profile`) y también **eliminar la política en línea** asociada al rol (`aws iam delete-role-policy`) antes de poder ejecutar `aws iam delete-role`.

5. **Si mañana la instancia también necesita subir archivos al bucket, ¿qué cambiarías y en cuál de los dos archivos?**

* **R:** Modificaría el archivo **`permisos.json`** (la política de permisos), ya que la política de confianza (`confianza.json`) no cambia porque sigue siendo el servicio EC2 quien asume el rol. En `permisos.json` agregaría la acción `s3:PutObject` junto a `s3:GetObject` (por ejemplo, `"Action": ["s3:GetObject", "s3:PutObject"]`) sobre el recurso `arn:aws:s3:::reportes-<tu-nombre>-<número>/*`, y volvería a aplicar la política en línea al rol.
