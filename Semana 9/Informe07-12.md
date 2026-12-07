# Práctica de SSH en parejas

**Estudiante:** Juan Alejandro Bravo Peñarreta
**Compañero:** Pablo Mora
**Sistema:** Ubuntu Server 24.04
**Fecha:** 07/12/2026

---

## 1. De qué trata

La idea era practicar cómo se trabaja con un servidor de forma remota, que es como se hace en una empresa: nadie se sienta frente al servidor, se entra por SSH con una cuenta propia y con permisos limitados.

Lo hicimos en dos rondas con Pablo:

- **Ronda 1:** yo fui el invitado y entré al servidor de Pablo con la cuenta `juanbravo` que él me creó.
- **Ronda 2:** yo fui el anfitrión, le creé la cuenta `pablomora` en mi servidor y lo vigilé mientras estaba dentro.

Los equipos estaban en la misma red:

| Equipo | IP |
|---|---|
| `server-juan` (mi servidor) | 172.20.0.20 |
| `pc-juan` (mi PC) | 172.20.0.120 |
| `server-pablo` | 172.20.0.10 |
| `pc-pablo` | 172.20.0.110 |

## 2. Antes de empezar

Revisé que SSH estuviera corriendo en mi servidor con `systemctl status ssh` (sale **active (running)**) y le hice ping al servidor de Pablo para confirmar que nos veíamos en la red.

![SSH activo](imagenes9/ssh-activo.png)

![Ping al servidor de Pablo](imagenes9/ping-pablo.png)

---

## 3. Ronda 1: entro al servidor de Pablo

Pablo creó mi usuario, el grupo `pareja` y la carpeta `/srv/compartida`. Luego me pasó su IP, mi usuario y la contraseña. Desde mi PC me conecté con:

```bash
ssh juanbravo@172.20.0.10
```

Como era la primera vez, SSH me mostró la huella del servidor y me preguntó si confiaba. Puse `yes` y se guardó en `known_hosts`. Después de la contraseña el prompt cambió a `juanbravo@server-pablo`, o sea que ya estaba dentro.

![Conexión al servidor de Pablo](imagenes9/conexion-server-pablo.png)

Creé mi carpeta `JuanBravo` dentro de `/srv/compartida` con un saludo. Lo curioso es que salió con el grupo `pareja` y no con el mío. Eso pasa porque la carpeta tiene el bit **setgid** (la `s` en `drwxrws---`), que hace que todo lo que se crea adentro herede el grupo de la carpeta.

Después probé hasta dónde podía llegar:

- `ls /home/pablo` → `Permission denied`, porque los "otros" no tienen permisos en su carpeta.
- `sudo apt update` → `juanbravo is not in the sudoers file`, no soy administrador.
- `cat /etc/shadow` → `Permission denied`, solo root puede leer las contraseñas.

![Pruebas de permisos](imagenes9/pruebas-permisos.png)

Que todo falle es justo lo que tiene que pasar: Pablo me dio acceso a una carpeta, no a todo su servidor. Y todo lo que hice quedó registrado en su `auth.log`, incluido el intento de `sudo`.

![auth.log del servidor de Pablo](imagenes9/authlog-pablo.png)

---

## 4. Ronda 2: Pablo entra a mi servidor

Ahora me tocó a mí preparar todo:

```bash
sudo adduser pablomora
sudo groupadd pareja
sudo usermod -aG pareja pablomora
sudo usermod -aG pareja juan
sudo mkdir /srv/compartida
sudo chown root:pareja /srv/compartida
sudo chmod 2770 /srv/compartida
```

El `770` le da todo al dueño y al grupo y nada a los demás, y el `2` es el setgid. La `-a` en `usermod` es importante para no quitarle a Pablo sus otros grupos. Tuve que cerrar sesión y volver a entrar para que mi usuario cargara el grupo nuevo.

![Grupo y carpeta](imagenes9/grupo-carpeta.png)

Mientras Pablo estaba conectado usé `who` y lo vi en `pts/5` conectado desde 172.20.0.110, que es su PC:

![who con Pablo conectado](imagenes9/who-pablo.png)

Cuando salió revisé su carpeta y su saludo, y con `last` vi su sesión de 15:15 a 15:16. La diferencia que entendí es que `who` muestra quién está **ahora**, y `last` guarda el **historial** aunque el usuario ya se haya ido.

![Carpeta y last](imagenes9/carpeta-last.png)

---

## 5. Retos

Los retos se hicieron en el servidor de Pablo, así que él hacía los cambios y yo veía qué me pasaba.

**Reto 1: me quita del grupo** (`sudo gpasswd -d juanbravo pareja`). En la sesión que ya tenía abierta pude seguir entrando a la carpeta. Recién al salir y volver a conectarme me salió `Permission denied`. Esto pasa porque Linux carga los grupos al iniciar sesión, entonces el cambio no afecta a una sesión que ya está abierta.

![Reto 1](imagenes9/reto1-sin-grupo.png)

**Reto 2: bloquea mi cuenta** (`sudo usermod -L juanbravo`). Aunque puse la contraseña correcta no me dejó entrar. El bloqueo le pone un `!` delante del hash en `/etc/shadow`, así que ninguna contraseña coincide. Se desbloquea con `usermod -U`.

![Reto 2](imagenes9/reto2-bloqueado.png)

**Reto 3: cambia mi contraseña** (`sudo passwd juanbravo`). Como administrador no necesita saber la anterior. Con mi clave vieja ya no entré, con la nueva sí.

**Reto 4: apaga SSH** (`sudo systemctl stop ssh`). Esto fue lo que más me sorprendió: me pude seguir conectando como si nada.

![Reto 4, sigue conectando](imagenes9/reto4-sigue-conectando.png)

En Ubuntu 24.04 el que escucha en el puerto 22 es `ssh.socket`, y cuando llega una conexión vuelve a levantar el servicio. Pablo tuvo que parar también el socket y ahí sí me salió el error:

![Connection refused](imagenes9/reto4-refused.png)

`Connection refused` quiere decir que el equipo sí responde pero nadie está escuchando en el puerto 22. Es distinto a `Connection timed out`, que sale cuando ni siquiera hay comunicación.

---

## 6. Problemas que tuvimos

| Problema | Por qué | Cómo lo arreglamos |
|---|---|---|
| SSH no arrancaba: `no hostkeys available` | Faltaban las claves del servidor. | `sudo ssh-keygen -A` y volver a iniciar SSH. |
| Con `stop ssh` seguía entrando | `ssh.socket` levanta el servicio. | `sudo systemctl stop ssh.socket ssh` |
| Sin el grupo seguía entrando a la carpeta | La sesión tenía los grupos de antes. | Cerrar sesión y volver a entrar. |

---

## 7. Lo que entendí

Como invitado me quedó claro que una cuenta en un servidor ajeno solo te deja hacer lo que el dueño decide, y que todo lo que haces queda registrado. Como anfitrión aprendí a dar acceso de forma controlada con un usuario, un grupo y una carpeta con `2770`, y a revisar quién entra con `who`, `last` y `auth.log`. Con los retos vi que el administrador puede cortar el acceso de varias formas, pero no todas son inmediatas: los grupos necesitan una sesión nueva y en Ubuntu 24.04 para apagar SSH hay que parar también el socket.
