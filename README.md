<div align="center">
  <img src="./Hatsune_Miku.webp" alt="Hatsune Miku" width="200"/>
  
  # Repaso Interactivo de Estructuras de Datos 📚
  
</div>

---

## 📌 ¿De qué trata este repositorio?

Este repositorio es una herramienta pedagógica diseñada para repasar las estructuras de datos fundamentales antes de entrar a temas avanzados. Se compone de dos partes principales:

1. **Una Presentación Interactiva (HTML/JS)** usando `Reveal.js`.
2. **Código de Ejemplo Completo en Java** utilizando Genéricos (`<T>`), listo para ser compilado y ejecutado.

El enfoque pedagógico **no es** enseñar a construir un arreglo paso a paso desde cero, sino comprender el **"Cuándo usar qué"**, analizando ventajas, desventajas y **Complejidad Algorítmica (Big O)** en escenarios de la vida real (como bases de datos, historiales de navegador o sistemas de alta concurrencia).

---

## 🚀 Contenido de la Presentación (`index.html`)

Al abrir el archivo `index.html` en cualquier navegador web, te encontrarás con unas diapositivas oscuras y modernas (Estilo STEAM EIA) que incluyen:

* **Estructuras Lineales**: Comparativas entre Vectores, Listas, Pilas, Colas y Colas de Prioridad.
* **Diagramas Vectoriales (SVGs)**: Dibujos explicativos de Listas Simples, Circulares, Dobles y Dobles Circulares.
* **Retos tipo LeetCode**: Desafíos de entrevistas técnicas para poner a prueba el conocimiento (Ej. Detectar ciclos en listas).
* **Árboles Binarios e Interactividad**:
  * Implementación interactiva visual de **Árboles Binarios de Búsqueda (BST)**.
  * Implementación interactiva visual de **Árboles AVL** (Auto-balanceo en tiempo real al insertar).
  * Animaciones en vivo de **Recorridos de Árboles** (Preorden, Inorden, Postorden) donde verás cada nodo iluminarse paso a paso.
* **Selección de Estructuras y Big O**: Ejemplos del mundo real (Ej. Búsquedas rápidas vs Inserciones masivas).

---

## 🐳 Presentación de Docker (`docker.html`)

Versión interactiva de la clase *"Docker"* de Lenguajes y Compiladores, con el mismo estilo que `index.html`, el logo de la Universidad EIA (`img/logo-eia-blanco.png`) y el logo actual de Docker (`img/docker-logo.svg`, tomado de docker.com). Se abre desde el botón **Docker** de la portada de `index.html`.

* **Contenedores**: qué son, imagen vs. contenedor (clase vs. objeto) y diagrama de máquinas virtuales vs. contenedores.
* **Primer contenedor**: instalación (Docker Desktop + WSL 2), `hello-world`, comandos básicos y ciclo de vida.
* **Linux en Docker**: `ubuntu` con `-it`, mantenerlo vivo con `tail -f /dev/null`, `exec`, `stop` y `kill`.
* **Puertos y logs**: nginx con `-p 8080:80`, explicado con diagrama y anatomía del comando.
* **Datos y redes**: MariaDB, volúmenes (bind mount, volume, tmpfs), phpMyAdmin y networks.
* **Laboratorio interactivo**: arma un `docker container run` y la página explica cada bandera y avisa de errores comunes.
* **Docker Compose**: de comandos a YAML, PostgreSQL + pgAdmin, y una app con MongoDB y `.env`.
* **Dockerfile**: instrucciones, ejemplo en Java, imagen propia de nginx para servir esta presentación, capas y caché.
* **Retos de diagnóstico** y una chuleta final de comandos.

Cada bloque de código tiene un botón **Copiar** para ejecutarlo directamente en la terminal.

### 📄 Chuleta en PDF (`chuleta/chuleta-docker.pdf`)

Resumen imprimible de 4 páginas con los principales comandos (contenedores, imágenes, volúmenes, redes, Compose, limpieza), los archivos (`Dockerfile`, `.dockerignore`, `docker-compose.yml`, `.env`), errores frecuentes y recetas listas para copiar. Se genera desde `chuleta/chuleta-docker.html`:

```bash
cd chuleta
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --no-pdf-header-footer \
  --virtual-time-budget=8000 --print-to-pdf="$PWD/chuleta-docker.pdf" "file://$PWD/chuleta-docker.html"
```

---

## 🦭 Presentación de Podman (`podman.html`)

Versión de la clase de contenedores usando **Podman**, con la misma estructura, estilo y diagramas que `docker.html` y el logo oficial del proyecto (`img/podman-mark.svg`, recortado del logo del repositorio de Podman). Se abre desde el botón **Podman** de la portada de `index.html`.

* **Contenedores y Podman**: qué problema resuelve, qué es Podman, VM vs. contenedores e imagen vs. contenedor.
* **Arquitectura y rootless**: las piezas de Podman (libpod, conmon, crun, Buildah…), qué pasa paso a paso en `podman container run`, Docker vs. Podman, `podman machine`, dónde se guarda cada cosa, qué es rootless, user namespaces, rootless vs. rootful y sus límites.
* **Primer contenedor**: Podman Desktop, `podman machine` (Windows/macOS), `quay.io/podman/hello`, nombres completos de imagen y equivalencias Docker → Podman.
* **Linux, puertos y logs**: los mismos ejercicios de `docker.html` (Ubuntu, nginx con `-p 8080:80`), con las diferencias de rootless (puertos ≥ 1024, `kill` sin `sudo`).
* **Datos y redes**: MariaDB, volúmenes (`:Z` con SELinux), phpMyAdmin y networks con DNS.
* **Laboratorio interactivo**: arma un `podman container run` (incluye `--pod`) y la página explica cada bandera y avisa de errores comunes.
* **Pods y Kubernetes**: `podman pod`, MariaDB + phpMyAdmin compartiendo `localhost`, `podman kube generate/play/down`.
* **Compose y servicios**: `podman compose` con los mismos `docker-compose.yml` y Quadlet (systemd).
* **Containerfile**, **retos de diagnóstico** y una tabla de **¿qué opción uso?** (run, red, pod, compose, kube, Quadlet, Podman Desktop).

### 📄 Chuleta en PDF (`chuleta/chuleta-podman.pdf`)

Resumen imprimible de 5 páginas: comandos (contenedores, imágenes, volúmenes, redes, pods, `podman machine`, limpieza), Compose, Kubernetes, Quadlet, archivos (`Containerfile`, `.containerignore`, `docker-compose.yml`, `.env`), errores frecuentes y recetas. Se genera desde `chuleta/chuleta-podman.html`:

```bash
cd chuleta
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --no-pdf-header-footer \
  --virtual-time-budget=8000 --print-to-pdf="$PWD/chuleta-podman.pdf" "file://$PWD/chuleta-podman.html"
```

---

## 💻 Código Fuente Java (`/presentacion_estructuras`)

Todo el código está diseñado usando **Genéricos de Java (`<T>`)** para mostrar buenas prácticas de programación orientada a objetos y estructuras tipadas.

### Archivos Disponibles:

#### 🔗 Listas Ligadas
* `EjemploListaSimple.java`: Nodos con un solo sentido.
* `EjemploListaCircular.java`: El último nodo vuelve a apuntar a la cabeza.
* `EjemploListaDoble.java`: Iteración bidireccional (`siguiente` y `anterior`).
* `EjemploListaDobleCircular.java`: Máxima flexibilidad, doblemente enlazada en ciclo continuo.

#### 🥞 Pilas y Colas
* `EjemploPilasColas.java`: Demostración usando las clases nativas de Java (`Stack` y `Queue`/`LinkedList`).

#### 🌳 Árboles
* `EjemploArboles.java`: Implementación desde cero de un Árbol Binario de Búsqueda (BST) y sus tres recorridos.
* `EjemploArbolAVL.java`: Implementación completa de un Árbol Auto-Balanceado con sus rotaciones simples y dobles para garantizar `O(log n)`.

#### 🧩 Integración
* `EjemploIntegracion.java`: Un ejercicio avanzado que combina dos estructuras: Recorre un árbol binario y almacena los resultados en una Cola de Prioridad.

---

## ⚙️ ¿Cómo usarlo?

1. **Presentación**: Simplemente haz doble clic en `index.html` (o `docker.html` / `podman.html`) para abrirlo en Chrome, Firefox o Edge. Utiliza las flechas de tu teclado para navegar (hay diapositivas horizontales y verticales).
2. **Ejecutar Java**: Puedes compilar y ejecutar cualquier archivo desde la terminal.
   ```bash
   cd presentacion_estructuras
   javac EjemploArbolAVL.java
   java EjemploArbolAVL
   ```

---
*Miku aprueba estudiar Estructuras de Datos. ¡Mucho éxito en el curso de Compiladores!* 🎵
