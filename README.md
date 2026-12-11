# Despliegue seguro en capas con Docker (DAW 0614)

Práctica del módulo **0614 Despliegue de Aplicaciones Web** (2º DAW).
Autor: Marcos Martínez Cossío

En esta práctica monto una aplicación en dos capas con Docker Compose:

- **Proxy (Nginx):** es lo único que se ve desde fuera. Escucha en el puerto 80 y en el 443, pasa todo a HTTPS, pone cabeceras de seguridad y guarda los logs en formato JSON.
- **App (Node.js + Express):** está escondida en una red interna de Docker. No tiene ningún puerto abierto hacia mi PC, se ejecuta con el usuario `node` (no root) y tiene un HEALTHCHECK para saber si está viva.

---

## 1. Estructura del proyecto

```
lab-0614-despliegue/
├── .gitignore
├── docker-compose.yml
├── README.md
├── app/
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
├── nginx/
│   ├── certs/
│   │   ├── app.daw.local.crt
│   │   └── app.daw.local.key   (NO se sube a Git)
│   └── conf.d/
│       └── app.conf
└── logs/
    └── nginx/
        └── app_access.json.log (NO se sube a Git)
```

---

## 2. Flujo de red

```
Cliente -> HTTPS (443) -> Proxy (Nginx) -> Internal Net -> Backend (Node:3000)
```

Explicado de forma sencilla:

1. El cliente entra por `http://app.daw.local` (puerto 80) y Nginx le manda a `https://` con un 301.
2. Por HTTPS (puerto 443) Nginx descifra la conexión con el certificado.
3. Nginx le pasa la petición a la app por la red `backend_net`, que es interna (`internal: true`). Desde fuera no se puede llegar a esa red.
4. La app contesta en el puerto 3000 y Nginx le devuelve la respuesta al cliente.

Redes de Docker:

| Red | Quién está | Para qué |
|-----|-----------|----------|
| `frontend_net` | proxy | Conectar Nginx con el exterior (puertos 80 y 443) |
| `backend_net` (internal) | proxy y app | Que Nginx hable con la app sin que la app salga a fuera |

---

## 3. Paso a paso para montarlo

### 3.1 Generar el certificado

Certificado autofirmado RSA de 2048 bits, válido 365 días y con SAN (para que los navegadores lo acepten con el nombre correcto):

```bash
mkdir -p nginx/certs nginx/conf.d logs/nginx

openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
 -keyout nginx/certs/app.daw.local.key \
 -out nginx/certs/app.daw.local.crt \
 -subj "/CN=app.daw.local/O=DAW/OU=DAW0614" \
 -addext "subjectAltName=DNS:app.daw.local,DNS:localhost,IP:127.0.0.1"
```

> Nota: hay que crear antes la carpeta `nginx/certs`, porque si no existe OpenSSL da el error *Can't open ... for writing*.
> En Git Bash, si falla el `-subj`, se pone `MSYS_NO_PATHCONV=1` delante del comando.

La clave privada (`.key`) está en el `.gitignore` y nunca se sube al repositorio.

### 3.2 Levantar el entorno

Con Docker Desktop abierto:

```bash
docker compose up -d --build
docker compose ps
```

Para pararlo:

```bash
docker compose down
```

> El aviso `the attribute version is obsolete` sale porque Compose v2 ya no usa la línea `version`. Solo es un aviso, no afecta.

---

## 4. Pruebas de verificación

| ID | Prueba | Comando | Resultado |
|----|--------|---------|-----------|
| 1 | Estado y salud de contenedores | `docker compose up -d --build` y `docker compose ps` | ✅ app `Up (healthy)`, proxy solo con 80 y 443 |
| 2 | Redirección HTTP -> HTTPS | `curl -I --resolve app.daw.local:80:127.0.0.1 http://app.daw.local/api/health` | ✅ `301 Moved Permanently` |
| 3 | TLS, certificado y cabeceras | `curl -kIv --resolve app.daw.local:443:127.0.0.1 https://app.daw.local/api/health` | ✅ TLS, CN, HTTP/2 y cabeceras |
| 4 | Cooperación Proxy -> App | `curl -ks --resolve app.daw.local:443:127.0.0.1 https://app.daw.local/api/info` | ✅ `protocolo_recibido: https` |
| 5 | Aislamiento y usuario sin privilegios | `curl -I http://127.0.0.1:3000/api/health` y `docker exec daw0614_app whoami` | ✅ No conecta / `node` |
| 6 | Logs en JSON | `tail -n 5 logs/nginx/app_access.json.log` | ✅ JSON válido |

### Prueba 1 – Estado y salud

```
NAME            IMAGE                                               COMMAND                  SERVICE   CREATED         STATUS                   PORTS
daw0614_app     desplieguesegurocapasdocker---marcos-martinez-app   "docker-entrypoint.s…"   app       2 minutes ago   Up 2 minutes (healthy)   3000/tcp
daw0614_proxy   nginx:1.27-alpine                                   "/docker-entrypoint.…"   proxy     2 minutes ago   Up 2 minutes             0.0.0.0:80->80/tcp, [::]:80->80/tcp, 0.0.0.0:443->443/tcp, [::]:443->443/tcp
```

**Qué significa:** la app está `healthy`, así que el HEALTHCHECK funciona. La app solo tiene `3000/tcp` sin `0.0.0.0`, o sea, el puerto existe dentro de Docker pero no está publicado en mi PC. El proxy es el único que publica puertos, y solo el 80 y el 443. Además el proxy no arranca hasta que la app está sana gracias a `depends_on` con `condition: service_healthy`.

### Prueba 2 – Redirección HTTP -> HTTPS

```
HTTP/1.1 301 Moved Permanently
Server: nginx/1.27.5
Content-Type: text/html
Content-Length: 169
Connection: keep-alive
Location: https://app.daw.local/api/health
```

**Qué significa:** si alguien entra por HTTP, Nginx le contesta con un 301 (redirección permanente) y le manda a la misma dirección pero con `https://`. Así nunca se navega sin cifrar.
(Aquí sale la versión de Nginx porque `server_tokens off` está puesto solo en el bloque del 443, que es el que sirve la aplicación.)

### Prueba 3 – Handshake TLS, certificado y cabeceras

> En Windows el curl de Git Bash usa *schannel* y no enseña la versión de TLS ni el certificado, y solo ofrece HTTP/1.1. Por eso lancé la prueba con OpenSSL:
> `CURL_SSL_BACKEND=openssl curl -kIv --resolve app.daw.local:443:127.0.0.1 https://app.daw.local/api/health`

```
curl: (7) Failed to connect to 127.0.0.1:3000 after 2035 ms: Could not connect to server
```

**Qué significa:** la conexión se hace con TLS 1.2/1.3 (las versiones antiguas e inseguras están desactivadas). El certificado es el mío, con `CN=app.daw.local`. La respuesta va por HTTP/2 con código 200. Además salen las tres cabeceras de seguridad:

- `Strict-Transport-Security` (HSTS): le dice al navegador que use siempre HTTPS durante un año.
- `X-Content-Type-Options: nosniff`: el navegador no intenta adivinar el tipo de archivo.
- `X-Frame-Options: DENY`: no se puede meter la web dentro de un iframe (evita el clickjacking).

Y `Server: nginx` sale sin número de versión gracias a `server_tokens off`, así no se dan pistas a un atacante.

### Prueba 4 – Cooperación Proxy -> App

```json
{"modulo":"0614 - Despliegue de Aplicaciones Web","entorno":"Laboratorio Integrador","hostname":"d060465ac67a","protocolo_recibido":"https","ip_cliente_propagada":"172.22.0.1","headers":{"host":"app.daw.local","x-forwarded-for":"172.22.0.1","x-forwarded-proto":"https"}}
```

**Qué significa:** la app habla por HTTP normal con Nginx, pero sabe que el cliente vino por HTTPS. Eso es gracias a que Nginx manda las cabeceras `X-Forwarded-*` y a que en Express está puesto `app.set('trust proxy', 1)`. La IP del cliente (`172.22.0.1`) es la puerta de enlace de Docker Desktop, que es por donde entra mi petición desde Windows.

### Prueba 5 – Aislamiento de red y usuario sin privilegios

```
$ curl -I http://127.0.0.1:3000/api/health
curl: (7) Failed to connect to 127.0.0.1:3000 after 2035 ms: Could not connect to server

$ docker exec daw0614_app whoami
node
```

**Qué significa:** desde mi PC no se puede entrar directamente a la app por el puerto 3000 (en Windows curl lo dice como "Could not connect", que es lo mismo que *Connection refused*). La única forma de llegar es pasando por Nginx. Y dentro del contenedor la app corre con el usuario `node`, no con `root`, así que si alguien la atacara tendría menos permisos.

### Prueba 6 – Logs estructurados en JSON

```json
{"time":"2026-12-11T08:21:57+00:00","remote_addr":"172.22.0.1","request_method":"HEAD","request_uri":"/api/health","status":200,"body_bytes_sent":0,"request_time":0.003,"http_referrer":"","http_user_agent":"curl/8.21.0","upstream_addr":"172.23.0.2:3000","upstream_response_time":"0.002","upstream_status":"200"}
{"time":"2026-12-11T08:22:00+00:00","remote_addr":"172.22.0.1","request_method":"GET","request_uri":"/api/info","status":200,"body_bytes_sent":270,"request_time":0.002,"http_referrer":"","http_user_agent":"curl/8.21.0","upstream_addr":"172.23.0.2:3000","upstream_response_time":"0.001","upstream_status":"200"}
```

**Qué significa:** cada petición se guarda como una línea JSON, así que se puede leer con programas como Grafana Loki o ELK sin tener que trocear el texto. Guarda cuánto tardó (`request_time`), a qué backend fue (`upstream_addr`) y qué respondió (`status` y `upstream_status`).
`upstream_addr` es `172.23.0.2`, que está en otra red distinta a la del cliente: es la red interna `backend_net`.
Los accesos van a `app_access.json.log` y los errores a `error.log` por separado. Solo se guardan aquí las peticiones del 443, porque el `access_log` está en ese bloque.

---

## 5. Seguridad del repositorio Git

En el `.gitignore` están:

```
node_modules/
npm-debug.log
nginx/certs/*.key
logs/nginx/*.log
.DS_Store
```

- La clave privada `.key` no está en ningún commit. Lo comprobé con `git log --all -- nginx/certs/app.daw.local.key`, que sale vacío.
- Tampoco se suben los logs ni `node_modules/`.

---

## 6. Problemas que me he encontrado y cómo los he solucionado

**1. OpenSSL no podía crear la clave**

Al generar el certificado me salió este error:

```
req: Can't open "nginx/certs/app.daw.local.key" for writing, No such file or directory
```

Pasaba porque la carpeta `nginx/certs` todavía no existía, y OpenSSL no crea carpetas solo. Lo solucioné creando antes las carpetas:

```bash
mkdir -p app nginx/certs nginx/conf.d logs/nginx
```

y volviendo a lanzar el comando de `openssl`.

**2. Errores en el Dockerfile y en el package.json**

Para crear los archivos usé bloques del tipo `cat > archivo << 'EOF' ... EOF`, que están pensados para pegarlos en la terminal. Yo los pegué dentro de los archivos en VS Code, así que cada archivo tenía una línea de más arriba (`cat > ...`) y otra abajo (`EOF`). VS Code marcaba error en el `Dockerfile` y en el `package.json`, y también estaban mal el `server.js` y el `app.conf`.

Lo solucioné abriendo cada archivo, borrando todo y pegando solo el código, sin el `cat` ni el `EOF`.

**3. Terminal en la carpeta equivocada**

En un momento la terminal estaba dentro de la carpeta `app`. Desde ahí los comandos con rutas como `app/server.js` no funcionaban, porque buscaba `app/app/server.js`. Lo arreglé volviendo a la raíz del proyecto con `cd ..`. Todos los comandos de la práctica se lanzan desde la raíz.

**4. Líneas cortadas en el enunciado**

En el PDF dos líneas salen partidas por el salto de página, y si se copian así fallan:

- En el `Dockerfile`, el `|| exit 1` del HEALTHCHECK tiene que ir en la misma línea que el `CMD wget ...`.
- En el `app.conf`, la cabecera `Strict-Transport-Security "max-age=31536000; includeSubDomains"` tiene que ir entera en una sola línea.

**5. La prueba 3 no enseñaba TLS ni HTTP/2**

La primera vez que lancé la prueba 3 salían bien las cabeceras de seguridad, pero no salía la versión de TLS ni el certificado, y la respuesta era `HTTP/1.1` en vez de `HTTP/2`. No era culpa de Nginx: el curl de Git Bash en Windows usa *schannel* (el cifrado de Windows), que solo ofrece HTTP/1.1 y no enseña los datos del certificado. Lo solucioné haciendo que curl use OpenSSL:

```bash
CURL_SSL_BACKEND=openssl curl -kIv --resolve app.daw.local:443:127.0.0.1 https://app.daw.local/api/health
```

**6. La prueba 5 no dice "Connection refused"**

El PDF dice que tiene que salir *Connection refused*, pero en Windows curl lo dice como `Could not connect to server`. Significa lo mismo: nadie está escuchando en el puerto 3000 de mi PC, porque la app no lo publica.

**7. Aviso de `version` obsoleto**

Al usar `docker compose` sale el aviso `the attribute version is obsolete`. Es solo un aviso, porque Compose v2 ya no usa esa línea. Lo dejé porque viene así en el enunciado, y todo funciona igual.

**8. Mensajes de los primeros commits**

Los primeros commits tienen mensajes poco claros («.key», «modificaciones que me daba problemas»). No los he cambiado porque ya estaban subidos a GitHub, y reescribir el historial da más problemas. A partir de ahí puse mensajes que explican lo que se hizo en cada commit.

---

## 7. Recomendaciones para producción real

Esto es un laboratorio. Para ponerlo en un servidor de verdad cambiaría lo siguiente:

- **Certificado de verdad:** en vez de uno autofirmado, usar Let's Encrypt con `certbot`, que es gratis y lo aceptan todos los navegadores sin avisos. Y programar la renovación automática, porque caducan cada 90 días.
- **Secretos bien guardados:** la clave privada y las contraseñas no deberían estar en una carpeta del proyecto. Se pueden guardar con **Docker Secrets** o con **HashiCorp Vault**.
- **Logs centralizados:** conectar el archivo `app_access.json.log` a **Grafana Loki** (con Promtail) o a **ELK** (Elasticsearch, Logstash y Kibana) para ver los logs en tiempo real, buscar errores y poner alertas.
- Quitar la línea `version: '3.8'` del `docker-compose.yml`, porque Compose v2 ya no la usa.