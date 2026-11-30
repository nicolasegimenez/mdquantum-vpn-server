# FTLS Server

Servidor Rust que acepta conexiones FTLS sobre TLS y retransmite conexiones TCP hacia destinos solicitados por el
cliente. El binario generado se llama `server`; el cliente SOCKS5 de referencia está en el repositorio hermano
`vpn-client` y se ejecuta por separado.

> [!WARNING]
> **Esta versión no está lista para exponerse a Internet ni para producción con clientes no confiables.** El servidor
> no autentica ni autoriza clientes y permite solicitar conexiones TCP a destinos arbitrarios. Además, el handshake
> TLS se espera dentro del bucle de aceptación, sin plazo límite ni límite de conexiones del lado servidor. Un cliente
> no confiable puede usarlo como proxy abierto o afectar la disponibilidad. Consulta [Seguridad y preparación para
> producción](#seguridad-y-preparación-para-producción) antes de desplegarlo.

## Estado y alcance

El alcance documentado en esta versión es:

- **Transporte SOCKS:** acepta una petición de destino y retransmite TCP. Los nombres se resuelven en el servidor y
  actualmente se selecciona una dirección IPv4. El cliente de referencia implementa SOCKS5 `CONNECT` sin
  autenticación; no implementa `BIND` ni `UDP ASSOCIATE`.
- **Transporte IP/TUN:** existe una ruta experimental en el servidor, pero no se debe considerar un VPN IP completo ni
  apto para producción. Depende de Linux (`/proc/sys/net/ipv4/ip_forward`), requiere privilegios para crear TUN y no
  configura por sí sola las rutas, NAT ni reglas de firewall del host.
- **Cifrado:** TLS protege el tramo cliente-servidor. No cifra automáticamente el tráfico desde el servidor hasta el
  destino; esa protección depende del protocolo de aplicación utilizado (por ejemplo, HTTPS).
- **Interoperabilidad:** cliente y servidor usan `ftls-lib` desde Git. Mantén sincronizados y validados los dos
  proyectos al publicar una versión.

No se declara aún una matriz de plataformas/arquitecturas ni una versión mínima de Rust (`rust-version`). Las
instrucciones de despliegue de este documento asumen Linux y deben verificarse en el sistema operativo y arquitectura
objetivo antes de distribuir un release.

## Requisitos

- Rust estable con soporte para la edición 2024 de Rust y Cargo.
- `Cargo.lock` versionado junto con el código de release; contiene la resolución de crates y la revisión Git de
  `ftls-lib`.
- Para ejecutar la prueba local: OpenSSL, Python 3 y `curl`.
- Para producción: un certificado TLS válido para el nombre DNS publicado, almacenamiento protegido de la clave
  privada, reglas de red explícitas y una forma de supervisar/reiniciar el proceso.

## Compilar y validar

Desde la raíz de este repositorio:

```sh
cargo fmt --all -- --check
cargo test --locked
cargo clippy --locked --all-targets -- -D warnings
cargo build --locked --release
```

El ejecutable se genera en `target/release/server` (o bajo el directorio configurado por `CARGO_TARGET_DIR`). Usa
`--locked` en CI y releases para fallar si el manifiesto y `Cargo.lock` no coinciden. Verifica las pruebas y la
compilación en cada plataforma destino; que compile en una máquina no certifica el resto de plataformas.

Antes de publicar un artefacto, registra como mínimo la revisión del código, la revisión de `ftls-lib`, la versión de
Rust, el target de compilación, el resultado de las pruebas, el hash SHA-256 del binario y un inventario de
dependencias. No publiques claves, certificados privados ni datos de prueba sensibles en el artefacto o el repositorio.

## Opciones de línea de comandos

El servidor requiere los tres argumentos siguientes:

| Opción | Requerida | Descripción |
| --- | --- | --- |
| `--cert <RUTA>` | Sí | Certificado(s) PEM del servidor; incluye la cadena necesaria para los clientes. |
| `--key <RUTA>` | Sí | Clave privada PEM correspondiente al certificado. |
| `--server-addr <IP:PUERTO>` | Sí | Dirección local donde se abre el listener TCP/TLS. |

Ejecuta `./target/release/server --help` para confirmar las opciones del binario construido. No hay valores por
defecto para estos argumentos.

## Prueba local de extremo a extremo

Esta prueba crea una CA y un certificado de servidor temporales, inicia un destino HTTP local, pasa la conexión por el
servidor FTLS y comprueba la respuesta a través del proxy SOCKS5. **Es solo para desarrollo**, escucha únicamente en
loopback y no sustituye la configuración de producción.

### 1. Crear archivos temporales

```sh
mkdir -p /tmp/ftls-test/www
printf 'FTLS tunnel OK\n' > /tmp/ftls-test/www/index.html

openssl req -x509 -newkey rsa:2048 -nodes -days 1 \
  -keyout /tmp/ftls-test/ca-key.pem \
  -out /tmp/ftls-test/ca.pem \
  -subj '/CN=ftls-test-ca' \
  -addext 'basicConstraints=critical,CA:TRUE' \
  -addext 'keyUsage=critical,keyCertSign,cRLSign'

openssl req -new -newkey rsa:2048 -nodes \
  -keyout /tmp/ftls-test/server-key.pem \
  -out /tmp/ftls-test/server.csr \
  -subj '/CN=localhost' \
  -addext 'basicConstraints=critical,CA:FALSE' \
  -addext 'keyUsage=critical,digitalSignature,keyEncipherment' \
  -addext 'extendedKeyUsage=serverAuth' \
  -addext 'subjectAltName=DNS:localhost'

openssl x509 -req -in /tmp/ftls-test/server.csr \
  -CA /tmp/ftls-test/ca.pem -CAkey /tmp/ftls-test/ca-key.pem \
  -CAcreateserial -out /tmp/ftls-test/server-cert.pem \
  -days 1 -sha256 -copy_extensions copy
```

### 2. Iniciar un destino HTTP de prueba

En una terminal:

```sh
python3 -m http.server 18080 --bind 127.0.0.1 --directory /tmp/ftls-test/www
```

### 3. Iniciar el servidor FTLS

Desde este repositorio, en otra terminal:

```sh
RUST_LOG=info cargo run -- --cert /tmp/ftls-test/server-cert.pem \
  --key /tmp/ftls-test/server-key.pem \
  --server-addr 127.0.0.1:18443
```

### 4. Iniciar el cliente SOCKS5

Desde el repositorio `vpn-client`, en otra terminal:

```sh
RUST_LOG=info cargo run -- --server-domain localhost --server-port 18443 \
  --server-cert /tmp/ftls-test/ca.pem --bind 127.0.0.1 --port 11080
```

`--server-cert` en el cliente es un archivo PEM con las CA de confianza. Cuando se especifica, **reemplaza** la lista
de raíces públicas incorporada; no se combina con ella.

### 5. Comprobar el túnel

En una cuarta terminal:

```sh
curl --fail --show-error --verbose --max-time 10 \
  --socks5 127.0.0.1:11080 http://127.0.0.1:18080/
```

El resultado esperado incluye `HTTP/1.0 200 OK` y el cuerpo `FTLS tunnel OK`. Detén los cuatro procesos al terminar.
Si una prueba falla, confirma que los procesos estén activos, que los puertos no estén ocupados y que el certificado
incluya `DNS:localhost` y esté firmado por la CA entregada al cliente.

## Despliegue de referencia en Linux

### Certificados y secretos

1. Publica el nombre DNS del servidor y emite un certificado de servidor con ese nombre en `subjectAltName`.
2. Configura `--cert` con el certificado del servidor y los intermediarios necesarios en formato PEM; configura
   `--key` con la clave privada correspondiente.
3. En el cliente, usa las raíces públicas predeterminadas cuando el servidor tenga una cadena emitida por una CA
   pública. Para una CA privada, proporciona su certificado raíz con `--server-cert` y verifica su huella por un canal
   independiente.
4. Protege la clave privada con permisos restringidos (por ejemplo, propietario de servicio y modo `0600`), evita
   incluirla en imágenes públicas y define un proceso de renovación. El servidor carga el certificado al arrancar;
   reinícialo tras renovarlo.

### Construcción y arranque

Construye en un entorno de release controlado:

```sh
cargo build --locked --release
```

Instala el binario en una ruta administrada por el sistema y ejecútalo como usuario sin privilegios para el uso SOCKS
(usa un puerto mayor a `1024`):

```sh
RUST_LOG=info /opt/ftls-server/bin/server \
  --cert /etc/ftls-server/tls/fullchain.pem \
  --key /etc/ftls-server/tls/privkey.pem \
  --server-addr 0.0.0.0:8443
```

Sustituye `0.0.0.0` por la interfaz prevista si no se debe escuchar en todas las interfaces IPv4. Si hay un balanceador
o proxy delante, debe operar como TCP/TLS passthrough: terminar TLS en el intermediario no es compatible con un
servidor que espera recibir directamente el handshake TLS de FTLS.

Configura un supervisor (por ejemplo, `systemd`) para reiniciar ante fallos, arrancar con la configuración aprobada y
mantener el proceso sin privilegios. El servicio SOCKS no necesita acceso a dispositivos TUN. El transporte IP/TUN es
experimental y no debe habilitarse como servicio de producción con el ejemplo anterior.

### Red y operación

- No publiques el puerto del servidor en una red abierta. Hasta implementar autenticación y autorización propias,
  limita la entrada mediante una red privada o una lista de IP de clientes en un firewall. Esto es mitigación de
  exposición, no autenticación del protocolo.
- Aplica también una política de **egress** en el host/red: el servidor acepta destinos TCP proporcionados por el
  cliente y no contiene una allowlist de destinos. Restringe destinos y puertos a lo estrictamente necesario.
- El cliente de referencia enlaza solo a `127.0.0.1` por defecto y rechaza direcciones no loopback porque no tiene
  autenticación SOCKS. No cambies esa protección exponiendo el proxy a la LAN o a Internet; cualquier proceso local
  puede usarlo.
- El cliente admite hasta 128 conexiones SOCKS simultáneas y aplica un timeout de 30 segundos al handshake SOCKS y a
  la conexión inicial con el servidor. Esos límites son del cliente; no constituyen límites de recursos del servidor.
- Los logs van a la salida estándar/error del proceso. `RUST_LOG=info` habilita el nivel informativo del servidor;
  `RUST_LOG=debug` puede aportar detalles durante el diagnóstico. Evita `trace` en producción: registra contenido de
  paquetes TUN en la ruta IP experimental.
- No hay endpoint de health/readiness ni exportación de métricas documentados. Un puerto TCP abierto solo prueba que
  hay un listener, no que TLS, FTLS, DNS o el acceso al destino funcionen. Usa una comprobación sintética autorizada
  extremo a extremo.
- No se implementa drenaje elegante de conexiones ni recarga en caliente de certificados. Planifica los reinicios y
  el impacto en conexiones activas.

## Seguridad y preparación para producción

### Bloqueadores antes de una exposición a clientes no confiables

No se debe considerar un release de producción pública hasta resolver, probar y documentar al menos lo siguiente:

1. **Autenticación/autorización de clientes:** hoy `with_no_client_auth()` acepta cualquier cliente TLS que llegue
   con un handshake válido. El protocolo no exige una identidad de cliente.
2. **Control de destinos y abuso:** el servidor conecta a destinos TCP arbitrarios, sin allowlist ni cuota. Añade
   política de destinos/puertos, límites de ancho de banda/conexiones y controles contra abuso.
3. **Disponibilidad:** el handshake TLS se espera secuencialmente en el bucle de `accept`, sin timeout. Un peer lento
   puede bloquear la aceptación de conexiones posteriores. Añade timeout, admisión concurrente acotada y pruebas de
   carga/DoS antes de Internet.
4. **Ciclo de vida del servicio:** define apagado ordenado, drenaje, límites de recursos, health/readiness y métricas
   o alertas que permitan operar y diagnosticar el servicio.
5. **Validación del transporte IP:** documenta y prueba de forma independiente permisos, rutas, forwarding, NAT,
   firewall, fugas y recuperación del estado del host; el código actual no configura una solución de red completa.
6. **Pruebas de release:** ejecuta pruebas unitarias, integración cliente-servidor, TLS/certificados, destinos
   permitidos y denegados, fallos DNS, límites de recursos y pruebas en cada target soportado.

TLS autentica el **servidor al cliente** mediante la validación del certificado; no equivale a autenticar al cliente.
El cliente de referencia ofrece `X25519MLKEM768` primero, pero la negociación post-cuántica depende del grupo que
realmente negocien ambos extremos. No anuncies protección post-cuántica garantizada sin comprobar la negociación en
el servidor y el cliente de cada release.

### Privacidad y tratamiento de datos

El operador del servidor puede observar las direcciones IP de clientes, destinos solicitados y metadatos de conexión;
el DNS de nombres solicitado se resuelve en el servidor. El tráfico entre el servidor y el destino no está cifrado por
FTLS, salvo que el protocolo de destino lo cifre. Define retención mínima de logs, controles de acceso, respuesta a
incidentes y avisos de privacidad antes de operar el servicio.

## Checklist de release

- [ ] Confirmar que `Cargo.lock` está versionado y que `cargo test --locked`, `cargo clippy --locked --all-targets -- -D warnings` y `cargo build --locked --release` pasan en CI.
- [ ] Fijar y probar la versión/toolchain de Rust y todos los targets realmente soportados; declarar `rust-version` cuando se establezca el mínimo.
- [ ] Resolver los bloqueadores de [Seguridad y preparación para producción](#seguridad-y-preparación-para-producción) o etiquetar claramente el artefacto como experimental y no apto para redes no confiables.
- [ ] Publicar el archivo de licencia completo y confirmar los términos de redistribución.
- [ ] Escanear dependencias, generar SBOM, registrar procedencia y hashes de artefactos, y definir el proceso de actualización y respuesta a vulnerabilidades.
- [ ] Validar certificados, renovación, firewall de entrada/salida, operación, alertas y recuperación en un entorno de staging equivalente al de producción.
- [ ] Publicar notas de versión con cambios incompatibles del protocolo y las revisiones exactas del cliente y `ftls-lib` compatibles.

## Licencia y reporte de vulnerabilidades

`Cargo.toml` declara `BUSL-1.1`, pero este repositorio no contiene actualmente un archivo `LICENSE` ni especifica aquí
los términos completos de redistribución, fecha de cambio y licencia posterior. El identificador SPDX del manifiesto no
sustituye el texto legal: incorpora y valida los términos aplicables antes de distribuir el software.

Tampoco hay una política `SECURITY.md` ni un canal de reporte privado documentado en este repositorio. Antes de una
publicación pública, establece un contacto para reportes de seguridad y un proceso de recepción, priorización y
divulgación coordinada; no publiques detalles de vulnerabilidades sin coordinar una corrección.
