# Actividad: ciclo de vida de un usuario IAM

## Objetivos alcanzados

Crear, consultar, editar, probar y eliminar un usuario IAM desde la AWS CLI, aplicando el principio de menor privilegio.

---

## Parte 1: Crear

### Paso 3

Se creó un usuario llamado **guillermo**:

```bash
aws iam create-user --user-name guillermo
```

![Creación del usuario guillermo](img/01_crear_usuario.png)

---

## Parte 2: Consultar y editar

### paso 6

Se renombró el usuario a **lector-guillermo**, se le asignó la etiqueta `area: desarrollo` y se consultó su información:

```bash
aws iam get-user --user-name lector-guillermo
```

![Consulta de usuario y etiquetas](img/02_consultar_usuario.png)

---

## Parte 3: Asignar permisos

### paso 8

Se adjuntó la política de solo lectura para EC2 (`AmazonEC2ReadOnlyAccess`) y se verificó la asignación:

```bash
aws iam list-attached-user-policies --user-name lector-guillermo
```

![Verificación de políticas adjuntas](img/03_adjuntar_politica.png)

---

## Parte 4: Probar permisos (Principio de menor privilegio)

### paso 12

Se realizaron pruebas con el perfil configurado `lector`:

1. **Lectura en EC2 permitida:**
   ```bash
   aws ec2 describe-instances --profile lector
   ```
2. **Acceso a IAM denegado (Principio de menor privilegio):**
   ```bash
   aws iam list-users --profile lector
   ```

![Pruebas de permisos y acceso denegado](img/04_probar_permisos.jpg)

---

## Parte 5: Desasociar políticas y revocar accesos

### paso 13

Se desasoció la política asignada y se verificó que el usuario ya no tiene permisos para listar instancias EC2 (`UnauthorizedOperation`):

```bash
aws iam list-attached-user-policies --user-name lector-guillermo
aws ec2 describe-instances --profile lector
```

![Revocación de políticas y bloqueo](img/05_desasociar_politica.png)

---

## Parte 6: Eliminar usuario

### paso 19

Se procedió a eliminar el usuario y se verificó la lista de usuarios para confirmar su eliminación exitosa:

```bash
aws iam list-users
```

![Confirmación de eliminación del usuario](img/06_eliminar_usuario.png)


### Preguntas de reflexion 

1. ¿Qué podía hacer el usuario justo después de crearlo, antes de adjuntarle una política? ¿Por qué?

* R: El usuario justo después de crearlo y antes de adjuntar le una politica no puede hacer absolutamente nada; porque AWS tiene una regla fundamental de seguridad, Default Deny: todo usuario recien creado nace con cero permisos. 

2. En el error del paso 13, ¿qué tres datos te dice el mensaje?

* R: El primer dato que describe el mensaje es (UnauthorizedOperation); esto quiere decir que ha ocurrido un error, es una operacion no autorizada. El segundo dato que describe el mensaje es; User: arn:aws:iam::000000000000:user/lector-guillermo is not authorized to perform, esto quiere decir que el usuario no esta autorizado para llevar a cabo. El tercer dato que describe el mensaje es ec2:DescribeInstances, debido a que ninguna política basada en la identidad permite la acción ec2:DescribeInstances.

3. ¿Por qué cambió el Arn al renombrar el usuario?

* R: porque el nombre del usuario forma parte literal de la direccion del ARN.

4. ¿Por qué AWS obliga a borrar las llaves antes de borrar el usuario?

* R: AWS obliga a borrar las llaves primero por mecanismo de seguridad para evitar que se caigan servicios críticos en producción por accidente y evitar que queden credenciales huérfanas: como las llaves pueden estar configuradas en servidores o aplicaciones activas, AWS prohíbe los borrados en cascada automáticos y exige revocar conscientemente el acceso programático antes de borrar el usuario, garantizando además que la eliminación quede registrada de forma independiente en la auditoría de seguridad.

5. ¿Qué pasaría si le hubieras dado AdministratorAccess en vez de solo lectura? ¿En qué caso real estaría justificado?

* R: Si le hubiera dado AdministratorAccess, el usuario habría obtenido control total e irrestricto sobre toda la cuenta de AWS, pudiendo crear, modificar o destruir cualquier servicio, base de datos, usuario o regla de seguridad, lo que es un riesgo crítico de costos o pérdida total de datos si las credenciales se filtran o comete un error. En el mundo real, el acceso total solo está justificado para un número reducido de ingenieros Cloud o DevOps principales que manejan la infraestructura global de la empresa, o para perfiles dedicados a configurar arquitecturas completas desde cero dentro de cuentas de prueba aisladas donde no existan datos sensibles de clientes.