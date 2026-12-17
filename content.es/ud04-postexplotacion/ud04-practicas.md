---
title: "UD04 · Prácticas"
weight: 2
bookToc: true
---

# UD04 · Prácticas

{{< ra "RA4:a,b,c,d" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [4.1 Administración remota, bien y mal](#práctica-41--administración-remota-bien-y-mal) | Guiada | ●○○ | 2,5 | RA4: a |
| [4.2 Auditoría de contraseñas](#práctica-42--auditoría-de-contraseñas) | Guiada | ●●○ | 3,5 | RA4: b |
| [4.3 Pivotaje hacia la intranet](#práctica-43--pivotaje-hacia-la-intranet) | Guiada | ●●● | 3 | RA4: c |
| [4.4 Persistencia y su detección](#práctica-44--persistencia-y-su-detección) | Autónoma | ●●● | 3 | RA4: d |
| **Total** | | | **12 h** | |

---

## Práctica 4.1 · Administración remota, bien y mal

{{< practica num="4.1" tipo="Guiada" duracion="2,5 h" nivel="1" ra="RA4: a" entorno="kali, puente · OpenSSH" entrega="remota/informe.md" >}}

#### Objetivo

Administrar un equipo por SSH de forma segura y entender por qué las mismas herramientas sirven para el abuso.

#### Desarrollo

1. En `puente`, configura SSH con **clave pública** (sin contraseña), `PermitRootLogin no` y `PasswordAuthentication no`.
2. Desde `kali`, administra `puente` por SSH: crea un usuario, mira servicios (`systemctl`), lee registros (`journalctl`).
3. Crea un **túnel local** para llegar a un servicio de `puente` que solo escucha en localhost: `ssh -L 8888:127.0.0.1:80 user@192.168.56.42`.
4. En `puente`, observa en `journalctl -u ssh` qué queda registrado de todo lo anterior: cada inicio de sesión, su IP y su hora.

#### Defensa

Lista las señales que vigilaría un defensor para distinguir tu administración legítima de un abuso: IP nueva, horario, cuentas de servicio, túneles inesperados. Indica cómo lo detectaría Wazuh.

#### Comprobación

- [ ] El acceso por contraseña y el de root están deshabilitados.
- [ ] Explicas qué registra `journalctl` de cada acción.

---

## Práctica 4.2 · Auditoría de contraseñas

{{< practica num="4.2" tipo="Guiada" duracion="3,5 h" nivel="2" ra="RA4: b" entorno="kali · John the Ripper, hashcat · Python/openssl" entrega="passwords/informe.md" >}}

#### Objetivo

Comprobar en la práctica cómo el algoritmo y la sal cambian por completo la resistencia de una contraseña, usando hashes **que tú generas**.

#### Desarrollo

1. Genera un fichero de hashes de prueba con cinco contraseñas que inventes (una del diccionario rockyou, una aleatoria corta, una frase de paso larga…), en tres formatos: MD5, SHA-256 con sal y bcrypt. Usa `openssl passwd` y un pequeño script de Python (`hashlib`, `bcrypt`).
2. Ataque de **diccionario** con John sobre los MD5:

    ```bash
    john --wordlist=/usr/share/wordlists/rockyou.txt hashes_md5.txt
    ```

3. Ataque de **fuerza bruta** acotado (por ejemplo, 6 caracteres) con hashcat sobre los MD5 y mide la velocidad (`Speed`).
4. Repite el diccionario sobre los **bcrypt**. Compara el tiempo con el de los MD5.
5. Completa una tabla: algoritmo, con/sin sal, ataque, ¿rota?, tiempo o velocidad.

#### Defensa

A partir de los resultados, redacta la **política de contraseñas** de MiTienda: longitud, frases de paso, Argon2id/bcrypt con sal, comprobación contra listas de filtradas, segundo factor. Enlázala con lo que estudia [Normativa](https://lorenalresusta.github.io/Normativa-Seguridad/) sobre medidas de seguridad.

#### Comprobación

- [ ] La frase de paso larga no cae por fuerza bruta en un tiempo razonable.
- [ ] La tabla muestra la diferencia de velocidad entre MD5 y bcrypt.
- [ ] Todos los hashes son de contraseñas inventadas para la práctica.

---

## Práctica 4.3 · Pivotaje hacia la intranet

{{< practica num="4.3" tipo="Guiada" duracion="3 h" nivel="3" ra="RA4: c" entorno="kali → puente → meta/soc · túneles SSH / SOCKS" entrega="pivotaje/informe.md" >}}

#### Objetivo

Alcanzar la intranet `10.10.20.0/24` a través de `puente`, demostrando el salto, y proponer cómo cortarlo.

#### Desarrollo

1. Comprueba desde `kali` que **no** llegas a `10.10.20.11` directamente.
2. Con una cuenta en `puente` (de la práctica 4.1), crea un proxy SOCKS: `ssh -D 1080 user@192.168.56.42`.
3. Configura `proxychains` en `kali` para usar ese proxy y escanea la intranet **a través** de `puente`:

    ```bash
    proxychains nmap -sT -Pn -p 22,80,445 10.10.20.11
    ```

4. Documenta qué servicios de la intranet quedan ahora a tu alcance.

#### Defensa

Diseña la regla de cortafuegos en `puente` (nftables) que impediría que una máquina de la zona expuesta inicie conexiones hacia la intranet, dejando solo lo imprescindible. Aplícala y comprueba que el pivotaje deja de funcionar. Explica cómo detectaría el defensor el tráfico lateral.

#### Comprobación

- [ ] Demuestras el acceso a la intranet antes de la regla y su bloqueo después.
- [ ] La regla sigue el principio de mínimo privilegio.

---

## Práctica 4.4 · Persistencia y su detección

{{< practica num="4.4" tipo="Autónoma" duracion="3 h" nivel="3" ra="RA4: d" entorno="meta o puente (copia) · cron/systemd, SSH · chkrootkit, rkhunter, Wazuh FIM" entrega="persistencia/informe.md" >}}

#### Objetivo

Instalar una forma de persistencia sencilla en una copia del laboratorio, detectarla con herramientas de defensa y eliminarla.

#### Enunciado

1. En una **copia** de `meta` o `puente`, instala **una** técnica de persistencia a elegir: una clave en `authorized_keys`, una tarea `cron` que abre una consola inversa, o un *timer* de systemd. Documenta cada paso con su hora.
2. Ponte en el papel del defensor: pasa `chkrootkit` y `rkhunter`, revisa `cron`, los *timers* de systemd, las cuentas y `authorized_keys`. Si hay `soc`, configura Wazuh FIM sobre esas rutas y mira si avisa.
3. ¿Qué detectó cada herramienta y qué no?
4. **Elimina** la persistencia y verifica que ya no está.

#### Comprobación

- [ ] La persistencia se instaló solo en una copia del laboratorio.
- [ ] Documentas qué la detectó y qué pasó desapercibido.
- [ ] El sistema queda limpio y verificado.
