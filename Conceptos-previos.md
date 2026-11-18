<html><head></head><body><h1>Conceptos previos para Arquitectura en la Nube – Nivel Intermedio</h1>
<p><strong>Guía rápida, práctica y con símiles de la vida real</strong></p>
<p>Este documento reúne las ideas que conviene tener claras antes (o durante) el curso. No es un tratado: cada tema tiene una definición corta, un símil cotidiano y un mini ejemplo que puedes ejecutar o leer.</p>
<p><strong>Cómo usarlo</strong></p>
<ul>
<li>No necesitas leerlo de corrido. Consulta el tema cuando aparezca en clase, en Platzi o en tu proyecto.</li>
<li>Cada tema indica en qué módulo lo verás: <strong>M1</strong> CI/CD · <strong>M2</strong> Contenedores · <strong>M3</strong> Despliegue · <strong>M4</strong> Redes · <strong>M5</strong> Terraform · <strong>M6</strong> Observabilidad.</li>
<li>Los comandos son para Linux o macOS (en Windows, usa WSL o Git Bash). Las salidas son ejemplos: las tuyas variarán.</li>
<li>Los símiles ayudan a entender la idea, no son exactos. Cuando el símil se queda corto, lo decimos.</li>
</ul>
<p><strong>Contenido</strong></p>
<ol>
<li>Cómputo y sistema operativo: CPU, RAM, almacenamiento, kernel, proceso e hilo, variables de entorno, permisos, señales y códigos de salida</li>
<li>Ejecución de programas: compilado vs. interpretado, dependencias, binario/artefacto/build, versionado semántico, fugas de memoria y OOM kill</li>
<li>Control de versiones: Git, Gitflow, GitOps, trunk-based, pull request, tags y releases, .gitignore y secretos</li>
<li>Redes: HTTP/HTTPS, DNS, firewall y puertos, TLS y certificados</li>
<li>Conceptos de nube: IaaS/PaaS/SaaS/serverless, VM vs. contenedor, infraestructura inmutable</li>
<li>Observabilidad: logs, métricas y trazas; logs estructurados; trazas distribuidas</li>
<li>Seguridad básica: cifrado, WAF y OWASP, superficie de ataque</li>
</ol>
<hr>
<h1>1. Cómputo y sistema operativo</h1>
<h2>1.1 CPU</h2>
<p><strong>Qué es:</strong> el componente que ejecuta las instrucciones de los programas. Tiene varios <strong>núcleos</strong> (cores), y cada núcleo puede atender una tarea a la vez (algunos exponen dos "hilos" por núcleo). El <strong>uso de CPU</strong> es qué porcentaje de su tiempo está ocupada; <strong>saturación</strong> es cuando hay más trabajo que capacidad y las tareas hacen fila.</p>
<p><strong>Símil:</strong> una cocina de restaurante. Cada núcleo es un cocinero. Con 4 cocineros se preparan 4 platos a la vez. Si llegan 40 pedidos, los pedidos hacen fila: el restaurante no se cae, pero todo se vuelve lento.</p>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-bash">nproc                 # cuántos núcleos ve este equipo
# 4

top                   # uso de CPU en vivo (salir con q)
# %Cpu(s): 92.0 us, 3.0 sy, 0.0 ni, 5.0 id ...
#          ^^^^ us = usuario (tus programas), id = idle (libre)

docker run --cpus=0.5 nginx   # limitar un contenedor a medio núcleo
</code></pre>
<p><strong>Por qué importa:</strong> los contenedores y Kubernetes asignan y limitan CPU. Una CPU saturada es una de las causas más comunes de latencia alta. <strong>Dónde lo verás:</strong> M2, M6.</p>
<h2>1.2 Memoria RAM</h2>
<p><strong>Qué es:</strong> la memoria rápida y temporal donde viven los programas mientras se ejecutan. Es mucho más rápida que el disco, pero <strong>se borra al apagar</strong> o al terminar el proceso.</p>
<p><strong>Símil:</strong> el escritorio donde trabajas versus el archivador de la oficina. El escritorio (RAM) es pequeño pero todo está al alcance de la mano. El archivador (disco) guarda mucho más, pero ir a buscar algo toma tiempo. Si el escritorio se llena, no puedes trabajar con más documentos abiertos.</p>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-bash">free -h
#                total   used   free  shared  buff/cache  available
# Mem:           7.7Gi  2.1Gi  3.9Gi   0.1Gi       1.7Gi      5.3Gi

docker run -m 256m nginx   # límite de memoria de 256 MB para el contenedor
</code></pre>
<p><strong>Por qué importa:</strong> si un contenedor supera su límite de memoria, el sistema lo mata (ver 2.5). Los límites de memoria son parte de cualquier despliegue serio. <strong>Dónde lo verás:</strong> M2, M6.</p>
<h2>1.3 Almacenamiento (bloque, archivos y objetos)</h2>
<p><strong>Qué es:</strong> donde los datos se guardan de forma <strong>persistente</strong>. En la nube hay tres tipos:</p>
<ul>
<li><strong>Bloque:</strong> un disco "crudo" que se conecta a una máquina (como un disco duro virtual).</li>
<li><strong>Archivos:</strong> carpetas y archivos compartidos por red (varias máquinas leen el mismo directorio).</li>
<li><strong>Objetos:</strong> un enorme depósito donde guardas "objetos" (fotos, backups, archivos de estado) identificados por un nombre único. No hay carpetas reales ni se edita "un pedacito": se reemplaza el objeto completo.</li>
</ul>
<p><strong>Símil:</strong></p>

Tipo | Símil
-- | --
Bloque | Un lote vacío: tú decides cómo construirlo y organizarlo
Archivos | Un archivador con carpetas que varias personas consultan
Objetos | Una bodega con casilleros etiquetados: dejas una caja, recibes una etiqueta, la recuperas completa


<p><strong>Dónde lo verás:</strong> M2.</p>
<h2>5.3 Infraestructura inmutable vs. mutable</h2>
<p><strong>Qué es:</strong> en la infraestructura <strong>mutable</strong> entras al servidor y lo modificas (instalas, actualizas, ajustas a mano). En la <strong>inmutable</strong> nunca modificas un servidor en uso: si hay que cambiar algo, construyes uno nuevo desde una plantilla (o imagen) y reemplazas al viejo.</p>
<p><strong>Símil:</strong> la famosa frase "mascotas vs. ganado". Una mascota tiene nombre, la cuidas y la curas cuando se enferma. El ganado se numera: si uno falla, se reemplaza por otro idéntico. O también: arreglar un carro por piezas durante años (cada carro termina siendo único e irrepetible) frente a cambiarlo por otro idéntico de fábrica.</p>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-text">Mutable:    ssh servidor1 -&gt; apt upgrade -&gt; editar configuración a mano
            (nadie sabe después en qué estado exacto quedó)

Inmutable:  construir imagen mi-app:1.3.0 -&gt; desplegar nuevas instancias -&gt;
            retirar las anteriores (1.2.0)
</code></pre>
<p><strong>Por qué importa:</strong> es la base de la reproducibilidad: contenedores, imágenes y Terraform asumen que el estado se describe en un archivo, no en "lo que alguien hizo un martes". <strong>Dónde lo verás:</strong> M2, M5.</p>
<hr>
<h1>6. Observabilidad</h1>
<h2>6.1 Logs, métricas y trazas</h2>
<p><strong>Qué es:</strong> los tres tipos de señales con los que un sistema "cuenta lo que le pasa".</p>
<ul>
<li><strong>Logs:</strong> registros de eventos, uno por uno ("a las 10:02 falló el pago").</li>
<li><strong>Métricas:</strong> números agregados en el tiempo (peticiones por segundo, % de CPU, errores por minuto).</li>
<li><strong>Trazas:</strong> el recorrido completo de una petición a través de varios servicios.</li>
</ul>
<p><strong>Símil (un carro):</strong> las <strong>métricas</strong> son el tablero (velocidad, temperatura, combustible: te dicen <em>cuánto</em> y <em>si algo anda mal</em>). Los <strong>logs</strong> son la bitácora o caja negra (te dicen <em>qué pasó exactamente</em> en un momento). Las <strong>trazas</strong> son el GPS con la ruta recorrida (te dicen <em>por dónde pasó</em> y <em>dónde se demoró</em>).</p>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-text">LOG:      2026-11-18T10:02:11Z ERROR pagos: timeout llamando a banco
MÉTRICA:  http_errores_5xx = 42 en los últimos 5 minutos
TRAZA:    petición #a91f -&gt; api (20ms) -&gt; pagos (30ms) -&gt; banco (2900ms)
</code></pre>
<p><strong>Regla práctica:</strong> la métrica avisa que hay un problema, la traza ubica dónde, el log explica por qué. <strong>Dónde lo verás:</strong> M6.</p>
<h2>6.2 Logs estructurados e identificador de correlación</h2>
<p><strong>Qué es:</strong> un log <strong>estructurado</strong> se escribe en un formato con campos (normalmente JSON) en lugar de texto libre, para poder filtrarlo y buscarlo. El <strong>identificador de correlación</strong> es un código único que acompaña a una petición por todos los servicios, para encontrar todos sus logs.</p>
<p><strong>Símil:</strong> un formulario con casillas frente a una carta escrita a mano. Es más fácil encontrar "todos los formularios con ciudad = Medellín" que leer mil cartas. Y el correlation ID es el <strong>número de pedido</strong> de un domicilio: lo ven la caja, la cocina y el repartidor, y con él reconstruyes toda la historia.</p>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-json">{"ts":"2026-11-18T10:02:11Z","nivel":"ERROR","servicio":"pagos",
 "correlation_id":"a91f-77c2","msg":"timeout llamando a banco","duracion_ms":2900}
</code></pre>
<pre><code class="language-bash">grep "a91f-77c2" *.log     # todos los eventos de esa petición, en todos los servicios
</code></pre>
<p><strong>Dónde lo verás:</strong> M6.</p>
<h2>6.3 Traza distribuida y span</h2>
<p><strong>Qué es:</strong> una <strong>traza</strong> es el recorrido completo de una petición; cada <strong>span</strong> es un tramo de ese recorrido (una llamada a un servicio, una consulta a la base de datos) con su hora de inicio y duración. Los spans se anidan como un árbol.</p>
<p><strong>Símil:</strong> el seguimiento de un paquete en una empresa de mensajería. La traza es el envío completo; cada span es un tramo ("recogido", "en bodega", "en reparto") con su hora de llegada y salida. Mirando los tramos ves enseguida cuál se demoró.</p>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-text">Traza a91f  (total 2950 ms)
└─ span: api.recibir_pedido            20 ms
   └─ span: pagos.cobrar            2900 ms   &lt;- aquí se fue el tiempo
      └─ span: banco.autorizar      2870 ms
</code></pre>
<p><strong>Cuidado:</strong> si un servicio no está instrumentado, la traza queda "cortada" y no verás qué pasó adentro. <strong>OpenTelemetry</strong> es el estándar abierto para generar estas señales. <strong>Dónde lo verás:</strong> M6.</p>
<hr>
<h1>7. Seguridad básica</h1>
<h2>7.1 Cifrado en tránsito vs. en reposo</h2>
<p><strong>Qué es:</strong> el cifrado <strong>en tránsito</strong> protege los datos mientras viajan por la red (TLS/HTTPS). El cifrado <strong>en reposo</strong> protege los datos mientras están guardados (en discos, bases de datos, buckets).</p>
<p><strong>Símil:</strong> un carro blindado de transporte de valores (en tránsito: protege el dinero mientras se mueve) frente a una caja fuerte en la bodega (en reposo: lo protege mientras está quieto). Necesitas ambos: de nada sirve una caja fuerte si el dinero viaja en una bolsa abierta.</p>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-bash">curl https://api.miapp.com/datos       # en tránsito: HTTPS
aws s3api get-bucket-encryption --bucket mi-bucket   # en reposo: ¿el bucket está cifrado?
</code></pre>
<p><strong>Dónde lo verás:</strong> M3, M4.</p>
<h2>7.2 WAF y OWASP Top 10</h2>
<p><strong>Qué es:</strong> <strong>OWASP Top 10</strong> es la lista publicada de las categorías de vulnerabilidad web más frecuentes (inyección SQL, control de acceso roto, configuración insegura, etc.). Un <strong>WAF</strong> (<em>Web Application Firewall</em>) inspecciona el <strong>contenido</strong> de las peticiones HTTP y bloquea las que coinciden con patrones de ataque.</p>
<p><strong>Símil:</strong> el firewall de red es el portero que revisa <strong>por cuál puerta</strong> llegas. El WAF es el vigilante que además <strong>revisa lo que traes en las manos</strong>: ve que entras por la puerta correcta, pero abre el paquete y detecta que lleva algo sospechoso.</p>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-text">Petición normal:       GET /productos?id=15            -&gt; permitida
Petición sospechosa:   GET /productos?id=15' OR '1'='1 -&gt; bloqueada por regla de inyección SQL
</code></pre>
<p><strong>Límite importante:</strong> un WAF <strong>no sustituye</strong> la autenticación ni un código seguro, y no detiene "todos los ataques": solo los que sus reglas reconocen. <strong>Dónde lo verás:</strong> M4.</p>
<h2>7.3 Superficie de ataque y exposición mínima</h2>
<p><strong>Qué es:</strong> la <strong>superficie de ataque</strong> es el conjunto de puntos por donde alguien podría intentar entrar (puertos abiertos, servicios publicados, credenciales, permisos). <strong>Exposición mínima</strong> significa abrir solo lo estrictamente necesario.</p>
<p><strong>Símil:</strong> las puertas y ventanas de una casa. Cuantas más tenga abiertas, más lugares hay que vigilar. Una base de datos no tiene por qué ser accesible desde internet, igual que la despensa no necesita puerta a la calle.</p>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-bash">ss -tlnp                           # qué puertos están escuchando en este equipo

docker run -p 5432:5432 postgres              # escucha en TODAS las interfaces (expuesta)
docker run -p 127.0.0.1:5432:5432 postgres    # solo accesible desde la propia máquina
</code></pre>
<p><strong>Regla práctica:</strong> por cada puerto o permiso abierto, pregúntate "¿quién lo necesita y para qué?". Si nadie responde, se cierra. <strong>Dónde lo verás:</strong> M4.</p>
<hr>
<p><em>Documento de apoyo para el nivel intermedio de Arquitectura en la Nube. Los símiles son ayudas didácticas; ante cualquier duda, la documentación oficial de cada herramienta es la fuente de referencia.</em></p></body></html>