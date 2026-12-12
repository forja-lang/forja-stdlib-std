# forja-stdlib-std

Librería estándar de **Forja (fa)** — 45+ módulos para I/O, matemáticas, texto, colecciones, redes, criptografía, concurrencia, formatos de datos, sistema y más.

## Uso

```fa
importar std/io
importar std/matematica
importar std/texto
```

Cada función se usa directamente tras importar el módulo:
```fa
importar std/io
importar std/ruta

funcion main() {
    imprimir("Archivo: " + ruta.nombre_archivo("/usr/local/bin/forja"))
}
```

## Módulos incluidos

### Herramientas básicas

| Módulo | Descripción | Funciones principales |
|--------|------------|----------------------|
| [`io`](io.fa) | Entrada/Salida por consola | `imprimir(mensaje)`, `imprimir_sin_salto(mensaje)`, `imprimir_varios(arr)`, `imprimir_linea()`, `pedir_texto(mensaje)`, `pedir_numero(mensaje)`, `mostrar_error(mensaje)`, `mostrar_advertencia(mensaje)`, `mostrar_info(mensaje)` |
| [`texto`](texto.fa) | Manipulación de strings (índices en bytes: pensado para ASCII) | `capitalizar(s)`, `contar_ocurrencias(texto, patron)`, `esta_vacio(s)`, `esta_en_blanco(s)`, `repetir_texto(s, veces)`, `recortar_izquierda(s)`, `recortar_derecha(s)`, `normalizar_espacios(s)`, `dividir_lineas(s)`, `palabras(s)`, `contar_palabras(s)`, `a_titulo(s)`, `rellenar_izquierda(s, ancho, relleno)`, `rellenar_derecha(s, ancho, relleno)`, `centrar(s, ancho)`, `es_solo_digitos(s)`, `es_numero(s)`, `quitar_prefijo(s, prefijo)`, `quitar_sufijo(s, sufijo)`, `abreviar(s, maximo, sufijo)`, `enmascarar(s, visibles)`, `envolver(s, ancho)` |
| [`matematica`](matematica.fa) | Funciones matemáticas y estadística | `absoluto(x)`, `signo(x)`, `maximo(a, b)`, `minimo(a, b)`, `limitar(valor, minimo, maximo)`, `potencia(base, exp)`, `potencia_modular(base, exp, modulo)`, `factorial(n)`, `es_par(n)`, `es_impar(n)`, `es_primo(n)`, `primos_hasta(n)`, `fibonacci(n)`, `combinaciones(n, k)`, `suma_digitos(n)`, `redondear(x)`, `redondear_a(x, decimales)`, `raiz_cuadrada(x)`, `suma_array(arr)`, `producto_array(arr)`, `maximo_array(arr)`, `minimo_array(arr)`, `promedio(arr)`, `mediana(arr)`, `moda(arr)`, `varianza(arr)`, `desviacion_estandar(arr)`, `porcentaje(parte, total)`, `mcd(a, b)`, `mcm(a, b)`, `exacto_desde_entero(n)`, `exacto_desde_decimal(d)`, `exacto_desde_texto(t)`, `redondear_exacto(e, decimales)`, `exacto_absoluto(e)`, `exacto_potencia(base, exp)` |
| [`colecciones`](colecciones.fa) | Operaciones funcionales sobre arreglos y mapas | `mapa(arr, callback)`, `plano_mapa(arr, callback)`, `filtrar(arr, callback)`, `reducir(arr, callback, valor_inicial)`, `encontrar(arr, callback)`, `alguno(arr, callback)`, `todos(arr, callback)`, `ordenar(arr)`, `ordenar_por(arr, callback)`, `agrupar_por(arr, callback)`, `contar_por(arr, callback)`, `particionar(arr, callback)`, `emparejar(a, b)`, `aplanar(arr)`, `aplanar_profundo(arr)`, `unico(arr)`, `invertir_arreglo(arr)`, `primero(arr)`, `primero_o(arr, por_defecto)`, `ultimo(arr)`, `ultimo_o(arr, por_defecto)`, `contiene_valor(arr, valor)`, `indice_de_valor(arr, valor)`, `segmento(arr, inicio, fin)`, `tomar(arr, n)`, `saltar(arr, n)`, `trocear(arr, tamano)`, `rango(inicio, fin, paso)`, `repetir_valor(valor, veces)`, `iguales(a, b)`, `claves(mapa)`, `valores(mapa)`, `pares(mapa)`, `obtener_o(mapa, clave, por_defecto)`, `fusionar(mapa1, mapa2)`, `filtrar_claves(mapa, callback)`, `invertir_mapa(mapa)`, `quitar_claves(mapa, claves)` |
| [`resultado`](resultado.fa) | Helpers y combinadores de `Resultado<T,E>` y `Opcion<T>` | `es_ok(v)`, `es_error(v)`, `desenvolver(v)`, `desenvolver_o(v, por_defecto)`, `mapear(v, callback)`, `mapear_error(v, callback)`, `encadenar(v, callback)`, `a_opcion(v)`, `desde_opcion(v, mensaje)`, `como_error(v, mensaje)`, `partir(v)`, `verificar_condicion(cond, mensaje)`, `recoger(arreglo)` |
| [`prueba`](prueba.fa) | Aserciones para tests | `asegurar(condicion)`, `asegurar_igual(nombre, obtenido, esperado)`, `asegurar_contiene(nombre, texto, fragmento)`, `asegurar_error(nombre, valor)`, `asegurar_alguno(nombre, valor)`, `asegurar_cerca(nombre, obtenido, esperado, tolerancia)`, `fallar(mensaje)` |
| [`ansi`](ansi.fa) | Secuencias ANSI para terminal: colores, cursor, pantalla | `limpiar_pantalla()`, `mover_cursor(fila, col)`, `guardar_cursor()`, `restaurar_cursor()`, `mostrar_cursor(visible)`, `subir(n)`, `bajar(n)`, `adelante(n)`, `atras(n)`, `rojo(texto)`, `verde(texto)`, `azul(texto)`, `cyan(texto)`, `magenta(texto)`, `amarillo(texto)`, `negro(texto)`, `blanco(texto)`, `color(r,g,b,texto)`, `titulo(texto)`, `beep()` y variantes `*_fondo()`, más `limpiar_linea()`, `limpiar_desde_cursor()` |
| [`tui`](tui.fa) | Terminal UI interactiva | `raw_mode(activar)`, `leer_tecla()`, `tamano_terminal()` |
| [`arg`](arg.fa) | Parser de banderas CLI | `parser(nombre_app, descripcion) → ArgParser`. Métodos de resultado: `presente(nombre)`, `texto(nombre)`, `entero(nombre, default)`, `booleano(nombre)`, `posicional(indice)`, `mostrar_ayuda()` |

### Sistema y entorno

| Módulo | Descripción | Funciones principales |
|--------|------------|----------------------|
| [`sistema`](sistema.fa) | Sistema operativo y entorno | `argumentos()`, `variable_entorno(nombre) → Opcion<Texto>`, `variable_entorno_o(nombre, def)`, `salir(codigo)`, `directorio_actual() → Resultado<Texto, ErrorSistema>`, `tiempo_ms()`, `timestamp_segundos()`, `sistema_operativo()`, `es_windows()`, `hostname()`, `usuario()`, `cpus()`, `directorio_temporal()`, `version_forja()` |
| [`env`](env.fa) | Variables de entorno avanzadas | `obtener_variable(nombre) → Opcion<Texto>`, `obtener_entero(nombre, default)`, `obtener_decimal(nombre, default)`, `obtener_booleano(nombre, default)`, `obtener_lista(nombre, separador)`, `requerir(nombre) → Resultado<Texto, ErrorEnv>`, `existe_variable(nombre) → Booleano`, `establecer(nombre, valor)`, `eliminar(nombre)`, `todos()`, `cargar_archivo(ruta)`, `expandir(texto)` |
| [`ruta`](ruta.fa) | Manipulación de rutas de archivos | `normalizar(ruta) → Texto`, `unir(base, parte) → Texto`, `extension(archivo) → Texto`, `sin_extension(archivo) → Texto`, `nombre_archivo(ruta) → Texto`, `dir_padre(ruta) → Texto`, `absoluta(ruta) → Resultado<Texto, ErrorRuta>`, `es_absoluta(ruta) → Booleano`, `sep() → Texto` |
| [`archivo`](archivo.fa) | Operaciones con archivos y directorios | `leer_archivo`, `escribir_archivo`, `existe_archivo`, `eliminar_archivo`, `copiar_archivo`, `mover_archivo`, `tamano_archivo`, `crear_directorio`, `eliminar_directorio`, `listar_directorio`, `listar_rutas`, `info_archivo`, `es_directorio`, `leer_lineas`, `escribir_lineas`, `agregar_texto`, `agregar_linea`, `contar_lineas`, `ruta_temporal`, `tamano_legible` |
| [`proceso`](proceso.fa) | Lanzar subprocesos | `ejecutar(comando) → SalidaProceso {stdout, stderr, codigo_salida}`, `ejecutar_con_stdin(comando, entrada)`, `ejecutar_en_dir(comando, dir)`, `stdout(comando)`, `stderr(comando)`, `codigo_salida(comando)`, `tuvo_exito(comando) → Booleano`, `pid_actual() → Entero`, `esta_ejecutando(pid) → Booleano` |
| [`temporizador`](temporizador.fa) | Timers, sleeps, mediciones | `nuevo(duracion_ms) → Timer` (métodos `aguardar()`, `cancelar()`, `restante_ms()`), `dormir(ms)`, `pausar(ms)`, `medir(inicio) → Medicion`, `ahora_ms()`, `medir_bloque(bloque) → Entero`, `dentro_de(ms, bloque) → Booleano` |
| [`señales`](señales.fa) | Manejo de señales POSIX | `manejar_sigint(handler)`, `manejar_sigterm(handler)`, `ignorar(senal)`, `enviar(pid, senal)` |

### Formatos de datos

| Módulo | Descripción | Funciones principales |
|--------|------------|----------------------|
| [`json`](json.fa) | Parseo y generación JSON | `parsear(texto)`, `serializar(valor)`, `validar(texto) → Booleano`, `bonito(valor)`, `obtener_ruta(valor, "a.b.0", def)`, `requerir_ruta(valor, ruta)`, `leer_json(ruta)`, `escribir_json(ruta, valor)`, `escribir_json_bonito(ruta, valor)` |
| [`csv`](csv.fa) | Parseo y generación CSV | `parsear(texto)`, `parsear_con_cabeceras(texto)`, `generar(filas)`, `generar_con_cabeceras(cabeceras, filas)`, `contar_filas(texto)`, `tomar_columnas(filas, indices)`, `leer_csv(ruta)`, `escribir_csv(ruta, filas)` |
| [`toml`](toml.fa) | Parseo y generación TOML | `parsear(texto) → Resultado<Mapa<Texto>, ErrorToml>`, `generar(mapa) → Resultado<Texto, ErrorToml>`, `obtener_valor(mapa, clave, def)`, `tiene(mapa, clave)`, `fijar(mapa, clave, valor)`, `quitar(mapa, clave)`, `leer_toml(ruta)`, `escribir_toml(ruta, mapa)` |
| [`codificacion`](codificacion.fa) | Base64, URL y Hex | `base64_codificar(texto) → Texto`, `base64_decodificar(texto) → Resultado`, `hex_codificar(texto) → Texto`, `hex_decodificar(hex) → Resultado`, `url_codificar(texto) → Texto`, `url_decodificar(texto) → Resultado` |
| [`hex`](hex.fa) | Conversión entre bases numéricas y hex | `hex_a_decimal(hex)`, `a_binario(hex)`, `a_octal(hex)`, `decimal_a_hex(n)`, `decimal_a_binario(n)`, `decimal_a_octal(n)`, `binario_a_decimal(bin)`, `binario_a_hex(bin)`, `texto_a_hex(texto)`, `hex_a_texto(hex)`, `y_bits(a,b)`, `o_bits(a,b)`, `xor_bits(a,b)`, `complemento(a)`, `desplazar_izquierda(a,n)`, `desplazar_derecha(a,n)`, `sumar(a,b)`, `restar(a,b)`, `multiplicar(a,b)`, `dividir_hex(a,b)`, `modulo(a,b)`, `potencia(a,exp)`, `mcd(a,b)`, `mcm(a,b)`, `medir(a)`, `iguales(a,b)`, `mayor_que(a,b)`, `menor_que(a,b)`, `validar_hex(s)`, `validar_binario(s)`, `validar_octal(s)`, `base_n_a_decimal(numero, base)`, `decimal_a_base_n(n, base)` |
| [`url`](url.fa) | Parseo y construcción de URLs | `parsear(url)`, `construir(esquema, host, puerto, ruta, query)`, `codificar(texto)`, `decodificar(texto)`, `query_parsear(query)`, `esquema_de(url)`, `host_de(url)`, `puerto_de(url)`, `ruta_de(url)`, `query_de(url)`, `es_valida(url)`, `obtener_parametro(url, clave, def)`, `con_parametro(url, clave, valor)`, `sin_parametro(url, clave)`, `sin_query(url)`, `unir_ruta(base, ruta)` |
| [`binario`](binario.fa) | Empaquetado binario. Los datos viajan como **hex** (2 caracteres por byte); endianness sin prefijo = little endian | `empaquetar(formato, valores)`, `desempaquetar(formato, datos)`, `escribir_entero(valor, tamano, big_endian)`, `leer_entero(datos, offset, tamano, big_endian)`, `tomar_bytes(datos, offset, cantidad)`, `concatenar(partes)`, `longitud_bytes(datos)`, `a_hex(datos)`, `desde_hex(hex)`, `tamano(formato)` |

### Criptografía y hash

| Módulo | Descripción | Funciones principales |
|--------|------------|----------------------|
| [`hash`](hash.fa) | Hashing criptográfico | `sha1(datos) → Resultado<Texto, ErrorHash>`, `sha224(datos)`, `sha256(datos)`, `sha384(datos)`, `sha512(datos)`, `hmac_sha256(clave, datos)` |
| [`crypto`](crypto.fa) | Criptografía: cifrado, AEAD, contraseñas | `bytes_aleatorios(n) → Resultado`, `sal(n)`, `igualdad_tiempo_constante(a,b) → Booleano`, `aes_encriptar(clave, iv, datos)`, `aes_desencriptar(clave, iv, cifrado)`, `aes_gcm_encriptar(clave, nonce, datos, ad)`, `aes_gcm_desencriptar(clave, nonce, cifrado, ad)`, `chacha20(clave, nonce, datos)`, `aead_encriptar(clave, nonce, datos, ad)`, `aead_desencriptar(clave, nonce, cifrado, ad)`, `scrypt(password, sal, n, r, longitud)`, `pbkdf2(password, sal, iteraciones, longitud)`, `hash_password(password)`, `verificar_password(password, hash) → Booleano` |

### Concurrencia y atómicos

| Módulo | Descripción | Funciones principales |
|--------|------------|----------------------|
| [`concurrencia`](concurrencia.fa) | Patrones de concurrencia alto nivel | `pool_trabajadores(num, procesar)`, `paralelo_for(inicio, fin, workers, callback)`, `mapa_paralelo(arr, workers, callback)`, `con_limite_tiempo(ms, callback)`, `reintentar(max_intentos, callback)` |
| [`atomicos`](atomicos.fa) | Primitivas lock-free | `entero_nuevo(valor_inicial) → ptr`, `entero_cargar(ptr) → Entero`, `entero_almacenar(ptr, valor)`, `entero_sumar(ptr, delta) → Entero`, `entero_intercambiar(ptr, valor) → Entero`, `entero_comparar_intercambiar(ptr, esperado, nuevo) → Booleano`, `booleano_nuevo(valor_inicial) → ptr`, `booleano_cargar(ptr) → Booleano`, `booleano_almacenar(ptr, valor)` |
| [`mmap`](mmap.fa) | Memory-Mapped Files | `abrir(ruta, offset, longitud, modo)`, `cerrar(handle)`, `leer(handle, offset, longitud)`, `escribir(handle, offset, datos)`, `sincronizar(handle)`, `tamano_archivo(ruta)`, `tamano_pagina() → Entero` |

### Redes y comunicación

| Módulo | Descripción | Funciones principales |
|--------|------------|----------------------|
| [`sockets`](sockets.fa) | Sockets TCP/UDP nativos | `conectar(direccion, puerto)`, `conectar_con_timeout(direccion, puerto, timeout_ms)`, `enviar(socket, datos)`, `recibir(socket, tamano)`, `recibir_simple(socket)`, `cerrar(socket)`, `escuchar(puerto)`, `escuchar_con_backlog(puerto, backlog)`, `aceptar(servidor)`, `udp_escuchar(puerto)`, `udp_enviar(socket, datos, direccion, puerto)`, `udp_recibir(socket, tamano)`, `udp_recibir_simple(socket)`, `es_valido(socket) → Booleano`, `obtener_info(socket)`, `direccion_local(socket)`, `direccion_remota(socket)`, `configurar_timeout(socket, segundos)` |
| [`red`](red.fa) | DNS, DoH, ICMP Ping, MAC | `validar_ipv4(ip) → Booleano`, `validar_ipv6(ip) → Booleano`, `validar_mac(mac) → Booleano`, `dns_resolver(host)`, `dns_resolver_tipo(host, tipo)`, `doh_resolver(host, servidor_doh)`, `ping(host)`, `interfaces()` |
| [`servidor_web`](servidor_web.fa) | Servidor HTTP/1.1 | `registrar_obtener(servidor, ruta, manejador)`, `enviar(servidor, ruta, manejador)`, `actualizar`, `eliminar`, `modificar_parcial`, `grupo(servidor, prefijo)`, `nombrar_ruta(servidor, nombre, ruta)`, `url_de(servidor, nombre, params)`, `usar(servidor, middleware)`, `servir_estaticos(servidor, prefijo, dir)`, `habilitar_cors(servidor)`, `habilitar_salud(servidor)`, `habilitar_seguridad(servidor, hsts)`, `fijar_max_cuerpo(servidor, max_bytes)`, `iniciar(servidor)`, `detener(servidor)`, `html(respuesta, contenido)`, `texto_plano(respuesta, contenido)`, `redirigir(respuesta, url)`, `error_respuesta(respuesta, codigo)` |
| [`redis`](redis.fa) | Cliente Redis (protocolo RESP) | `conectar(host, puerto)`, `comando_crudo(cliente, argumentos)`, `fijar(cliente, clave, valor)`, `fijar_por_segundos(cliente, clave, valor, segundos)`, `traer(cliente, clave)`, `eliminar(cliente, clave)`, `existe(cliente, clave)`, `expirar(cliente, clave, segundos)`, `segundos_de_vida(cliente, clave)`, `incrementar(cliente, clave)`, `incrementar_en(cliente, clave, delta)`, `hash_fijar`, `hash_obtener`, `hash_obtener_todo`, `hash_eliminar`, `lista_empujar`, `lista_sacar`, `lista_largo`, `publicar(cliente, nombre_canal, mensaje)`, `ping`, `autenticar`, `seleccionar`, `recibir_crudo`, `desconectar` |
| [`trabajos`](trabajos.fa) | Cola de trabajos en Redis | `cola(cliente_redis, nombre, max_intentos)`, `encolar(cola, trabajo)`, `sacar(cola)`, `pendientes(cola)`, `fallidos(cola)`, `reintentar(cola, trabajo, motivo)`, `procesar(cola, manejador, maximo)` |
| [`sesion`](sesion.fa) | Sesiones con cookie firmada y CSRF | `almacen(secreto, duracion_segundos, seguro)`, `almacen_redis(cliente_redis, secreto, duracion_segundos, seguro)`, `crear(almacen, datos)`, `buscar(almacen, id)`, `invalidar(almacen, id)`, `renovar(almacen, sesion)`, `rotar(almacen, sesion)`, `limpiar_expiradas(almacen)`, `firmar(id, secreto)`, `verificar(cookie, secreto)`, `leer_de_solicitud(almacen, solicitud)`, `fijar_cookie(respuesta, almacen, sesion)`, `borrar_cookie(respuesta)`, `token_csrf(almacen, sesion)`, `csrf_valido(almacen, sesion, token)` |
| [`auth`](auth.fa) | Registro y login con rate limit | `autenticador(almacen_sesiones, buscar_usuario, maximo_intentos, ventana_segundos)`, `registrar(guardia, identificador, contrasena, crear_usuario)`, `iniciar_sesion(guardia, solicitud, respuesta, identificador, contrasena)`, `cerrar_sesion(guardia, solicitud, respuesta)`, `sesion_actual(guardia, solicitud)`, `hash_contrasena(contrasena)`, `verificar_contrasena(contrasena, hash)`, `problemas_de_contrasena(contrasena)`, `es_error(valor)`, `error_de(valor)`, `valor_de(valor)` |
| [`limitador`](limitador.fa) | Rate limiting por clave y ventana | `limitador(maximo, ventana_segundos)`, `permitir(l, clave)`, `restantes(l, clave)`, `espera_ms(l, clave)`, `reiniciar(l, clave)`, `limpiar(l)` |
| [`plantillas`](plantillas.fa) | Plantillas de texto con escape de HTML (SSR) | `escapar_html(texto)`, `interpolar(plantilla, datos)`, `interpolar_filas(plantilla, filas)`. Marcas: `{{clave}}` (escapado), `{{{clave}}}` (crudo), `{% si %}`/`{% sino %}`/`{% fin %}`, `{% para x en lista %}` |
| [`cliente_http`](cliente_http.fa) | Cliente HTTP/1.1 | `obtener(url)`, `obtener_con_opciones(url, opciones)`, `enviar(url, cuerpo)`, `enviar_con_opciones(url, cuerpo, opciones)`, `actualizar(url, cuerpo)`, `eliminar(url)`, `modificar_parcial(url, cuerpo)` |
| [`servidor_h2`](servidor_h2.fa) | Servidor HTTP/2 (h2c) | `obtener(servidor, ruta, manejador)`, `enviar(servidor, ruta, manejador)`, `actualizar(servidor, ruta, manejador)`, `eliminar(servidor, ruta, manejador)`, `usar(servidor, middleware)`, `iniciar(servidor)`, `detener(servidor)` |
| [`cliente_h2`](cliente_h2.fa) | Cliente HTTP/2 (h2c) | `obtener(url)`, `obtener_con_opciones(url, opciones)`, `enviar(url, cuerpo)`, `enviar_con_opciones(url, cuerpo, opciones)`, `actualizar(url, cuerpo)`, `eliminar(url)`, `modificar_parcial(url, cuerpo)` |
| [`cliente_h3`](cliente_h3.fa) | Cliente HTTP/3 (QUIC) | `h3_obtener(url) → Resultado<RespuestaH3, Texto>`, `h3_enviar(url, cuerpo)`, `h3_solicitud(metodo, url, cabeceras, cuerpo)` |
| [`quic`](quic.fa) | Transporte QUIC (RFC 9000) | `quic_conectar(host, puerto) → Resultado<ConexionQUIC, Texto>`. Métodos: `abrir_stream()`, `enviar(datos)`, `recibir(max_bytes)`, `cerrar()` |
| [`websocket`](websocket.fa) | WebSocket (RFC 6455) | `aceptar(socket, cabeceras)`, `conectar(url)`. Métodos de conexión: `enviar_texto(mensaje)`, `enviar_binario(datos)`, `recibir_texto()`, `enviar_ping()`, `enviar_pong()`, `cerrar(mensaje)`, `esta_abierta() → Booleano` |
| [`tls`](tls.fa) | TLS/SSL | `conectar(host, puerto) → Resultado<Entero, ErrorTLS>`, `conectar_con_pin(host, puerto, pin_sha256)`, `enviar(conn, datos)`, `recibir(conn, tamano)`, `cerrar(conn)` |

### Bases de datos

| Módulo | Descripción | Funciones principales |
|--------|------------|----------------------|
| [`sqlite`](sqlite.fa) | Base de datos SQLite | `abrir(ruta)`, `cerrar(conexion)`, `ejecutar(conexion, sql)`, `consultar(conexion, sql)`, `consultar_una(conexion, sql)`, `ejecutar_con_parametros(conexion, sql, valores)`, `consultar_con_parametros(conexion, sql, valores)`, `ultimo_id(conexion)`, `transaccion(conexion)`, `confirmar(conexion)`, `deshacer(conexion)`, `tablas(conexion)`, `columnas(conexion, tabla)`, `ejecutar_simple(conexion, sql)` |

### Aleatoriedad y logging

| Módulo | Descripción | Funciones principales |
|--------|------------|----------------------|
| [`aleatorio`](aleatorio.fa) | Números aleatorios (xorshift32) | `semilla(valor)`, `entero(max)`, `entero_entre(minimo, maximo)`, `decimal()`, `decimal_entre(minimo, maximo)`, `booleano_aleatorio()`, `elemento(arr)`, `elegir(arr)`, `muestra(arr, cantidad)`, `ponderado(opciones, pesos)`, `mezclar(arr)` |
| [`log`](log.fa) | Logging estructurado | `configurar(nivel, archivo)`, `depurar(mensaje)`, `informacion(mensaje)`, `advertencia(mensaje)`, `error(mensaje)`, `critico(mensaje)`, y variantes `*_con(mensaje, campos)` que agregan `clave=valor` ordenados |
| [`perfilado`](perfilado.fa) | Benchmarks y profiling | `iniciar(etiqueta)`, `detener(etiqueta) → Resultado<ReportePerfilado, ErrorPerfilado>`, `medir(etiqueta, iteraciones, bloque) → Resultado<ReportePerfilado, ErrorPerfilado>`, `reportes() → Arreglo<ReportePerfilado>` |

### Fechas

| Módulo | Descripción | Funciones principales |
|--------|------------|----------------------|
| [`fecha`](fecha.fa) | Fechas y horas | `ahora()`, `hoy()`, `hora_actual()`, `formatear(ts, formato)`, `parsear(texto, formato)`, `formato_largo(ts)`, `formato_corto(ts)`, `iso(ts)`, `componentes(ts) → Mapa`, `timestamp_actual()`, `sumar_segundos/dias/horas(ts, n)`, `diferencia_segundos/dias(a, b)`, `inicio_del_dia(ts)`, `es_bisiesto(anio)`, `dias_del_mes(anio, mes)`, `es_fin_de_semana(ts)` |

### Interoperabilidad

| Módulo | Descripción | Funciones principales |
|--------|------------|----------------------|
| [`ffi`](ffi.fa) | Foreign Function Interface | `cargar_libreria(ruta) → Resultado<(), ErrorFFI>`, `esta_cargada(ruta) → Booleano`, `obtener_funcion(ruta, nombre)`, `llamar_entero(fn_ptr, args)`, `llamar_texto(fn_ptr, args)`, `liberar(ruta) → Resultado<(), ErrorFFI>` |

## Ejemplo

```fa
importar std/io
importar std/ruta
importar std/env
importar std/perfilado

funcion main() {
    perfilado.iniciar("main")

    variable ruta_abs = ruta.absoluta(".")
    imprimir("Directorio: " + ruta_abs)

    variable usuario_opt = env.obtener_variable("USER")
    coincidir (usuario_opt) {
        caso Alguno(v) -> { imprimir("Usuario: " + v) }
        caso Ninguno ->   { imprimir("Usuario: desconocido") }
    }

    variable reporte = perfilado.detener("main")
    imprimir("Tiempo: " + reporte.tiempo_total_ms + "ms")
}
```
