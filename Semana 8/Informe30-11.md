# Configuración de la red y administración de usuarios y grupos

**Estudiante:** Juan Alejandro Bravo Peñarreta
**Tema:** Grupo 1
**Fecha:** 30/11/2026

---

## 1. Configuración de la red

### Lo básico

Para que un equipo se conecte a una red necesita estos datos:

- **Interfaz:** la tarjeta de red por donde sale el tráfico. En Ubuntu se llama algo como `enp0s3`.
- **IP:** la dirección del equipo dentro de la red, por ejemplo `192.168.1.50`.
- **Máscara:** dice qué parte de la IP es la red. Lo normal es `255.255.255.0` o `/24`.
- **Gateway:** la IP del router, por donde el equipo sale a otras redes o a Internet.
- **DNS:** convierte nombres como `google.com` en IPs.

![Esquema de red](imagenes8/esquema-red.png)

### IP estática o DHCP

Con **DHCP** el router le da la IP al equipo automáticamente, y esa IP puede cambiar. Con **IP estática** la ponemos nosotros y no cambia. Por eso a un servidor le conviene IP estática, así los demás siempre lo encuentran en la misma dirección. Para un PC normal DHCP es más práctico.

### Netplan

En Ubuntu Server la red se configura en un archivo `.yaml` dentro de `/etc/netplan/`. Un ejemplo con IP estática:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses: [192.168.1.50/24]
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8]
```

Si fuera por DHCP bastaría con poner `dhcp4: true`. Hay que respetar los espacios porque YAML no acepta tabulaciones. Después se guarda y se aplica con `sudo netplan apply`.

### Modos de red en VirtualBox

- **NAT:** la VM tiene Internet pero nadie de fuera puede entrar a ella. Sirve para instalar paquetes.
- **Puente:** la VM queda en la misma red que mi PC, como un equipo más. Es el que conviene para un servidor.
- **Red interna:** solo se ven las VMs entre sí. Sirve para hacer laboratorios aislados.
- **Solo anfitrión:** la VM solo se comunica con mi PC. Sirve para entrar por SSH sin exponerla a la red.

### Comandos

| Comando | Qué hace |
|---|---|
| `ip a` | Muestra las interfaces y sus IPs. |
| `ip route` | Muestra las rutas. La línea `default via` es el gateway. |
| `ping` | Prueba si hay conexión con otro equipo. |
| `hostnamectl` | Muestra o cambia el nombre del equipo. |
| `/etc/netplan/*.yaml` | Archivos donde está la configuración de red. |
| `sudo netplan apply` | Aplica los cambios de Netplan. |

---

## 2. Usuarios y grupos

### Tipos de usuario

- **root:** el administrador, puede hacer todo (UID 0).
- **Usuarios de servicio:** los usan programas como `www-data` o `mysql`. No inician sesión.
- **Usuarios normales:** las personas que usan el equipo (desde UID 1000).

### Archivos

- **/etc/passwd:** la lista de usuarios, con su UID, su carpeta personal y su shell. Ejemplo: `juan:x:1001:1001::/home/juan:/bin/bash`.
- **/etc/shadow:** las contraseñas cifradas. Solo root puede leerlo.
- **/etc/group:** los grupos y quién está en cada uno. Ejemplo: `desarrollo:x:1002:juan,maria`.

### Comandos

| Comando | Qué hace |
|---|---|
| `adduser juan` | Crea el usuario con su carpeta y contraseña. |
| `usermod -aG grupo juan` | Agrega a juan a un grupo. Sin la `-a` lo saca de sus otros grupos. |
| `deluser juan` | Elimina el usuario. |
| `passwd juan` | Cambia la contraseña. |
| `groupadd grupo` | Crea un grupo. |
| `id juan` | Muestra el UID y los grupos de juan. |
| `chown usuario:grupo archivo` | Cambia el dueño y el grupo de un archivo. |
| `chmod 770 archivo` | Cambia los permisos. |

### Permisos y sudo

Cada archivo tiene un dueño, un grupo y permisos para tres tipos de usuario: dueño, grupo y otros. Los permisos son leer (r = 4), escribir (w = 2) y ejecutar (x = 1). Se suman, por ejemplo `7 = rwx` y `5 = r-x`. Entonces `chmod 770` da todo al dueño y al grupo, y nada a los demás.

`sudo` deja ejecutar un comando como administrador usando tu propia contraseña. Solo pueden usarlo los usuarios del grupo `sudo`. Es más seguro que entrar como root y queda registrado quién hizo qué.

### Ejemplo: carpeta para un grupo

```bash
sudo groupadd desarrollo
sudo usermod -aG desarrollo juan
sudo usermod -aG desarrollo maria
sudo mkdir /srv/proyecto
sudo chown root:desarrollo /srv/proyecto
sudo chmod 770 /srv/proyecto
```

Así juan y maria pueden trabajar en la carpeta, pero un usuario que no está en el grupo no puede ni entrar.

![Permisos del grupo](imagenes8/permisos-grupo.png)

---

## 3. Lo que entendí

Para que un servidor funcione en red hay que tener bien la IP, la máscara, el gateway y el DNS, y en Ubuntu Server eso se hace en Netplan. En la parte de usuarios, lo más útil es trabajar con grupos: en vez de dar permisos a cada persona, se los doy al grupo y solo agrego o quito usuarios.
