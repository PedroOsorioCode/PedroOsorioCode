# De los hilos al paradigma reactivo
> La programación moderna no puede entenderse sin comprender cómo un procesador ejecuta múltiples tareas de manera concurrente. Los hilos han sido, durante décadas, la forma en que los sistemas operativos y los lenguajes de programación permiten aprovechar al máximo el hardware, distribuyendo el trabajo entre núcleos y recursos compartidos. <br> <br>
Sin embargo, a medida que las aplicaciones comenzaron a manejar miles de peticiones simultáneas —como en sistemas web y microservicios—, el modelo clásico de hilos mostró sus límites en consumo de recursos y escalabilidad. Esto dio paso a nuevos enfoques como la programación asíncrona y, más recientemente, la programación reactiva, que replantea cómo manejamos la concurrencia en aplicaciones modernas.  <br> <br>
En este artículo recorreremos un camino progresivo: desde los fundamentos de hilos en la arquitectura de un computador, pasando por su implementación en Java y en frameworks como Spring, hasta llegar a las técnicas más actuales de concurrencia con WebFlux y el modelo reactivo. El objetivo es comprender no solo cómo funcionan los hilos, sino también cuándo conviene usarlos y qué ventajas ofrece el modelo reactivo frente al tradicional.

# Indice

## Parte I. Fundamentos de hilos y procesadores

* [1.1. Hilos vs Infraestructura](#id1)
* [1.2. Construcción de hilos en JAVA](#id2)
* [1.3. Hilos con anotaciones de Spring](#id3)
* [1.4. Hilos virtuales](#id4)

## Parte II. Transición hacia lo reactivo

* [2.1. ¿Qué es programación reactiva?](#id5)
* [2.2. ¿Qué es webflux?](#id6)
* [2.3. Comparativo ExecutorService vs Webflux](#id7)
* [2.4. Comparativo Async vs Webflux](#id8)
* [2.5. Comparativo Intrastructura](#id9)
* [2.6. Recomendaciones para elección al implementar hilos](#id10)

## Contenido
## Parte I. Fundamentos de hilos y procesadores

# <div id='id1'/>
## 1.1. Hilos vs Infraestructura

Antes de entrar en la programación, es necesario entender cómo los conceptos de proceso e hilo nacen directamente de la forma en que los procesadores ejecutan tareas.

### 1.1. Procesos e hilos

**Proceso:** Es una instancia en ejecución de un programa. Contiene su propio espacio de memoria, registros, pila y contexto. Cuando ejecutamos una aplicación (por ejemplo, un navegador), el sistema operativo crea un proceso para ella.

**Hilo (Thread):** Es la unidad mínima de ejecución dentro de un proceso. Varios hilos pueden vivir dentro del mismo proceso y compartir recursos como memoria y archivos abiertos, pero cada hilo mantiene su propio contador de programa, registros y pila.

**En otras palabras:** un proceso es el “contenedor”, y los hilos son las “líneas de trabajo” que realizan tareas en paralelo dentro de ese contenedor.

### 1.2. Ejecución en el CPU

#### 1.2.1 El CPU ejecuta instrucciones una a una
- Imagina el CPU como un trabajador muy rápido que solo puede hacer una cosa a la vez: sumar, restar, mover datos, comparar, etc.
- Para no estar yendo todo el tiempo al “archivo central” (la memoria RAM), guarda los datos más usados en registros (una especie de “notas en su mano”) y en caché (un cuaderno pequeño y rápido al lado suyo).

#### 1.2.2 El sistema operativo decide quién trabaja en cada momento
- Como hay muchos programas y tareas queriendo usar al mismo trabajador (el CPU), el sistema operativo es como el jefe de turno, que dice:

    - “Ahora trabaja en el navegador.”
    - “Ahora en el reproductor de música.”
    - “Ahora en el programa de chat.”
    - A este cambio de turno se le llama scheduling.

#### 1.2.3 Los hilos ayudan a no perder tiempo
- El CPU es rapidísimo, pero algunas tareas son lentas (por ejemplo, esperar que llegue un archivo de internet o que el disco duro devuelva un dato).
- Si solo hubiera un hilo, el CPU se quedaría de brazos cruzados esperando esa respuesta lenta.
- Con varios hilos, el CPU puede decir:

    - “Este hilo está esperando internet, mientras tanto voy a trabajar en otro hilo que sí tiene trabajo listo.”
    - Así, el CPU aprovecha mejor su tiempo y la computadora parece más ágil.

### 1.3. Evolución histórica

**Décadas de 1960–1970:** Los sistemas operativos como MULTICS y luego Unix introdujeron el concepto de multiprogramación: varios procesos en memoria, alternando su ejecución en un único CPU.

**Década de 1980:** Aparecen los primeros procesadores con soporte de multitarea más eficiente y la noción de multithreading a nivel de software.

**Década de 1990:** Surgen los procesadores con múltiples núcleos lógicos, como el Hyper-Threading de Intel (2002), que permitía simular dos hilos en un mismo núcleo físico.

**Década de 2000 en adelante:** La industria transiciona a múltiples núcleos físicos en un solo chip (dual-core, quad-core, etc.), volviendo natural la ejecución real en paralelo de múltiples hilos.

**Hoy en día:** Es común encontrar procesadores con decenas de núcleos y soporte de hilos simultáneos (ej. 16 núcleos / 32 hilos), diseñados para manejar aplicaciones altamente concurrentes como servidores web, videojuegos o análisis de datos.

### 1.4. Relación con la programación

Cuando un programador crea un hilo en Java, este no existe solo en el lenguaje: realmente corresponde a un hilo gestionado por el sistema operativo, que el CPU agenda junto con los demás.

El reto surge cuando hay más hilos de los que el procesador puede manejar en paralelo, lo que obliga al sistema a alternar entre ellos (context switching), con un coste de rendimiento.

Crear un hilo en Java es pedirle al sistema operativo un trabajador más. Pero si tienes más trabajadores que puestos de trabajo en tu fábrica (núcleos del CPU), el jefe (el sistema operativo) los pone a turnarse, y ese cambio de turno también cuesta tiempo.

# <div id='id2'/>
## 1.2. Construcción de hilos en JAVA

### Contexto histórico

El soporte para multihilos (multithreading) en Java existe desde su primera versión (Java 1.0, lanzada en 1995).
Desde su nacimiento, Java fue diseñado con la concurrencia como parte del lenguaje, algo que lo diferenciaba de C o C++ en esa época, donde crear hilos dependía del sistema operativo.

Con los años, se han agregado mecanismos más potentes (como `ExecutorService` en Java 5, ForkJoinPool en Java 7 y los hilos virtuales en Java 19), pero las bases siguen siendo las mismas:

- Thread es la clase base para representar un hilo.
- Runnable es una interfaz que define la tarea a ejecutar.

### Extendiendo la clase Thread

Versión: Java 1.0  
Descripción: La forma más directa y antigua de crear un hilo.
Se crea una subclase de Thread y se sobreescribe el método run().
Al llamar a start(), el sistema crea un hilo del sistema operativo y ejecuta run() en paralelo al hilo principal.

📘 Uso típico: cuando quieres personalizar directamente el comportamiento del hilo o acceder a métodos de la clase Thread (como getName() o getId()).

- **Ejemplo:**
    ```java
    public class MiHilo extends Thread {
        public void run() {
            System.out.println("Ejecutando en: " + Thread.currentThread().getName());
        }
    }

    // Uso
    new MiHilo().start();
    ```

### Implementando la interfaz Runnable

Versión: Java 1.0  
Descripción: Permite separar la tarea (qué se ejecuta) de la infraestructura (cómo se ejecuta).
Se crea una clase que implementa Runnable y su método run(), y luego se pasa esa instancia a un objeto Thread.

📘 Ventaja:
Favorece la herencia múltiple lógica, ya que Java no permite heredar de más de una clase.
Por tanto, puedes extender otra clase mientras defines la tarea a ejecutar.

Esta forma fue la más usada durante años y es la base sobre la que se construyen APIs modernas como ExecutorService.

- **Ejemplo**
    ```java
    public class MiTarea implements Runnable {
        public void run() {
            System.out.println("Desde hilo: " + Thread.currentThread().getName());
        }
    }

    // Uso
    Thread hilo = new Thread(new MiTarea());
    hilo.start();
    ```

### Usando expresiones lambda

Versión: Java 8 (2014)  
Descripción: A partir de Java 8, las interfaces funcionales como Runnable pueden implementarse con expresiones lambda, simplificando la sintaxis.
No cambia la lógica interna del hilo, solo la forma más compacta de definir la tarea.

📘 Ventaja:
Código más limpio y declarativo.
Ideal cuando se usa junto con APIs concurrentes modernas (como Executors.newFixedThreadPool() o CompletableFuture).

- Usando expresiones lambda
    ```java
    Thread hilo = new Thread(() -> System.out.println("Hola desde un hilo"));
    hilo.start();
    ```
### Usando Executor Service

El ExecutorService fue introducido en Java 5 (año 2004) dentro del paquete java.util.concurrent.
Esta versión marcó un cambio importante en cómo Java maneja la concurrencia, porque antes el programador debía crear, iniciar y detener manualmente los hilos, lo cual era ineficiente y propenso a errores.

Con ExecutorService, Java introdujo un modelo de gestión de hilos a nivel de “pools” (grupos de hilos reutilizables), liberando al desarrollador de los detalles de bajo nivel.

### ¿Qué es?

ExecutorService es una interfaz que abstrae la ejecución de tareas concurrentes.
En lugar de crear manualmente hilos con new Thread(...), delegas la ejecución a un pool de hilos (thread pool) administrado por el sistema.

Esto significa que:

- Los hilos se crean una vez y se reutilizan para múltiples tareas.
- Puedes controlar cuántos hilos se usan simultáneamente.
- Se evita el costo de creación/destrucción constante de hilos.
- Se mejora el rendimiento en sistemas con muchas tareas pequeñas.

### ¿Por qué es importante?

- El objetivo principal es separar el qué del cómo:
- Tú defines qué tarea ejecutar (Runnable o Callable).
- El ExecutorService decide cómo y cuándo ejecutarla, usando su propio conjunto de hilos.
- Esto facilita construir sistemas escalables sin preocuparte por los detalles del hardware o el sistema operativo.

### Ejemplo conceptual (sin código)

    Imagina que tienes un restaurante:

    Antes (con Thread): cada cliente que llegaba obligaba a contratar un nuevo mesero.

    Ahora (con ExecutorService): tienes una plantilla fija de meseros (hilos) que atienden a los clientes (tareas) conforme van llegando.

    💡 Así evitas tener cientos de meseros activos (costoso) y aprovechas mejor los recursos.

### Tipos de pools más usados

Java ofrece métodos listos en la clase Executors para crear distintos tipos de ExecutorService:

| Método| Descripción| Uso común|
| ----- | ------------------------ | ------------------- |
| `newSingleThreadExecutor()` | Un solo hilo que ejecuta tareas secuencialmente.       | Procesos en serie o tareas que no deben solaparse.                              |
| `newFixedThreadPool(n)`     | Crea un grupo de tamaño fijo con `n` hilos.            | Servidores o aplicaciones donde el número de tareas concurrentes es controlado. |
| `newCachedThreadPool()`     | Crea hilos dinámicamente según la carga y los recicla. | Procesos muy variables en cantidad de tareas.                                   |
| `newScheduledThreadPool(n)` | Permite programar tareas periódicas o con retraso.     | Ejecución de tareas planificadas (timers, cron jobs).                           |

### Ejemplos de tipos de pools en Java
- newSingleThreadExecutor()

```java
import java.util.concurrent.*;

public class SingleThreadExample {
    public static void main(String[] args) {
        ExecutorService executor = Executors.newSingleThreadExecutor();
        for (int i = 1; i <= 3; i++) {
            int taskId = i;
            executor.submit(() -> System.out.println("Tarea " + taskId + " ejecutada por " + Thread.currentThread().getName()));
        }
        executor.shutdown();
    }
}
```
**Explicación:** Solo existe un hilo, así que las tareas se ejecutan una detrás de otra, en orden. Ideal para procesos secuenciales.

- newFixedThreadPool(int n)
```java
import java.util.concurrent.*;

public class FixedThreadPoolExample {
    public static void main(String[] args) {
        ExecutorService executor = Executors.newFixedThreadPool(3);
        for (int i = 1; i <= 6; i++) {
            int taskId = i;
            executor.submit(() -> System.out.println("Tarea " + taskId + " ejecutada por " + Thread.currentThread().getName()));
        }
        executor.shutdown();
    }
}
```
**Explicación:** Se crean 3 hilos fijos, y las 6 tareas se distribuyen entre ellos. Mientras unos hilos trabajan, otros esperan su turno.

- newCachedThreadPool()
```java
import java.util.concurrent.*;

public class CachedThreadPoolExample {
    public static void main(String[] args) {
        ExecutorService executor = Executors.newCachedThreadPool();
        for (int i = 1; i <= 5; i++) {
            int taskId = i;
            executor.submit(() -> {
                System.out.println("Tarea " + taskId + " ejecutada por " + Thread.currentThread().getName());
                try { Thread.sleep(1000); } catch (InterruptedException e) { }
            });
        }
        executor.shutdown();
    }
}
```
**Explicación:** El pool crea nuevos hilos según la carga y los recicla si quedan inactivos. Es útil cuando las tareas son cortas o llegan de forma irregular.

- newScheduledThreadPool(int n)
```java
import java.util.concurrent.*;

public class ScheduledThreadPoolExample {
    public static void main(String[] args) {
        ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(2);
        scheduler.schedule(() -> System.out.println("Tarea programada ejecutada una vez"), 2, TimeUnit.SECONDS);
        scheduler.scheduleAtFixedRate(() -> System.out.println("Tarea periódica cada 3 segundos"), 1, 3, TimeUnit.SECONDS);
    }
}
```
**Explicación:** Permite ejecutar tareas con retraso o de manera periódica.  
El primer método (schedule) se ejecuta una sola vez, mientras que scheduleAtFixedRate repite la tarea en intervalos definidos.

### ¿Qué se puede configurar en un hilo?

| Configuración | Descripción | Ejemplo / Uso|
| -------------  | -------------- | ------- |
| **Nombre del hilo**       | Permite identificar el hilo en logs o debugging.            | `t.setName("worker-1");`              |
| **Prioridad**             | Define la importancia relativa del hilo (1–10).             | `t.setPriority(Thread.MAX_PRIORITY);` |
| **Daemon**                | Si es `true`, el hilo no bloquea el fin del programa.       | `t.setDaemon(true);`                  |
| **Timeouts/Interrupción** | Controla cuándo detener un hilo que se demora demasiado.    | `future.cancel(true);`                |
| **Pool size**             | Número de hilos simultáneos en el `ExecutorService`.        | `Executors.newFixedThreadPool(3);`    |
| **Queue capacity**        | Tamaño máximo de tareas en espera antes de rechazar nuevas. | `new ArrayBlockingQueue<>(5);`        |

- **Ejemplos:** nombre, prioridad, Daemon
```java
int poolSize = 3;
ThreadFactory factory = new ThreadFactory() {
    private int count = 1;
    public Thread newThread(Runnable r) {
        Thread t = new Thread(r);
        t.setName("fixed-pool-" + count++);
        t.setPriority(Thread.MAX_PRIORITY);
        t.setDaemon(false);
        return t;
    }
};

ExecutorService executor = Executors.newFixedThreadPool(poolSize, factory);
```
- Solo 3 hilos activos a la vez (poolSize = 3).
- Si hay más tareas, esperan en una cola.
- Todos los hilos del pool se crearán usando tu ThreadFactory, por lo que:
    - Se llamarán fixed-pool-1, fixed-pool-2, fixed-pool-3.
    - Tendrán prioridad máxima(10)
    - No serán daemon.

| Tipo de hilo| ¿La JVM espera que termine? | Cuándo |
| --- | -------- | ---------------------- |
| **Normal (`daemon = false`)** | ✅ Sí                        | Tareas críticas, servidores, procesos principales |
| **Daemon (`daemon = true`)**  | ❌ No                        | Limpieza, monitoreo, tareas auxiliares            |

# <div id='id3'/>
## 1.3. Hilos con anotaciones de Spring

### Spring Framework entra en juego (alrededor de 2009)

Spring detecta que muchos proyectos Java repetían el mismo patrón:
crear ExecutorService, manejar excepciones, cerrar hilos, etc.

Entonces, introduce soporte declarativo para la concurrencia:

- Anotaciones como @Async
- Configuración automática de pools de hilos
- Integración transparente con el contexto Spring
- Así, el desarrollador deja de pensar en los hilos directamente y se concentra en la lógica.

### Anotación @Async
Spring proporciona la anotación @Async para ejecutar métodos de forma asincrónica en segundo plano:

- Configuración mínima
    Primero debes habilitar la ejecución asincrónica:
    ```java
    @SpringBootApplication
    @EnableAsync
    public class TuAplicacion {
        public static void main(String[] args) {
            SpringApplication.run(TuAplicacion.class, args);
        }
    }
    ```
- Ejemplo de clase de servicio con @Async
    ```java
    @Service
    public class TareaAsincronaService {

        @Async
        public CompletableFuture<String> ejecutarLento() throws InterruptedException {
            Thread.sleep(5000); // Simula una tarea lenta
            return CompletableFuture.completedFuture("Tarea completada");
        }
    }
    ```

- Llamada desde un controlador
    ```java
    @RestController
    @RequestMapping("/tarea")
    public class TareaController {

        private final TareaAsincronaService tareaService;

        public TareaController(TareaAsincronaService tareaService) {
            this.tareaService = tareaService;
        }

        @GetMapping
        public ResponseEntity<String> ejecutar() {
            tareaService.ejecutarLento(); // Se ejecuta en segundo plano
            return ResponseEntity.ok("Ejecutando...");
        }
    }
    ```

- Aplicar configuraciones personalizadas a los hilos
    ```java
    @Configuration
    public class AsyncConfig implements AsyncConfigurer {

        @Override
        @Bean(name = "tareaExecutor")
        public Executor getAsyncExecutor() {
            ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
            executor.setCorePoolSize(5);                    // Hilos mínimos activos
            executor.setMaxPoolSize(10);                    // Hilos máximos
            executor.setQueueCapacity(100);                 // Capacidad de la cola
            executor.setThreadNamePrefix("HiloAsync-");     // Nombre para seguimiento
            executor.setWaitForTasksToCompleteOnShutdown(true); // Espera al apagar
            executor.setAwaitTerminationSeconds(30);             // Máximo tiempo de espera
            executor.initialize();
            return executor;
        }

        // Manejo de excepciones no capturadas
        @Override
        public AsyncUncaughtExceptionHandler getAsyncUncaughtExceptionHandler() {
            return (ex, method, params) -> {
                System.err.println("Excepción en método async: " + method.getName());
                ex.printStackTrace();
            };
        }
    }
    ```

- Aplicar Async con el Executor (Configuración) creada
    ```java
    @Service
    public class TareaAsincronaService {

        @Async("tareaExecutor")
        public CompletableFuture<String> ejecutar() throws InterruptedException {
            Thread.sleep(3000); // Simulación
            return CompletableFuture.completedFuture("Ejecutado con éxito");
        }
    }
    ```

### ¿Qué es ThreadPoolTaskExecutor?
Es un pool (grupo) de hilos reutilizables gestionado por Spring. En lugar de crear un hilo nuevo cada vez, los hilos se reutilizan para ejecutar múltiples tareas de forma eficiente.

- Tabla de configuración de ThreadPoolTaskExecutor
    | Configuración| Descripción         | Ejemplo/Comportamiento|
    | ------------ | ------------------- | --------------------- |
    | `setCorePoolSize(int)`                         | Número **mínimo** de hilos que el pool mantiene activos, aunque estén inactivos.            | Siempre habrá al menos estos hilos listos. Si llegan tareas, se usan primero.     |
    | `setMaxPoolSize(int)`                          | Número **máximo** de hilos que se pueden crear (incluye los core).                          | Se usan si la cola se llena y aún hay tareas en espera.                           |
    | `setQueueCapacity(int)`                        | Número de tareas que se pueden **esperar en cola** mientras los hilos están ocupados.       | Si los core están llenos, las tareas se encolan aquí antes de crear nuevos hilos. |
    | `setThreadNamePrefix(String)`                  | Prefijo para los nombres de hilos, útil para depuración y logs.                             | Ej.: `HiloAsync-1`, `HiloAsync-2`, etc.                                           |
    | `setWaitForTasksToCompleteOnShutdown(boolean)` | Si `true`, espera que se terminen las tareas en ejecución al apagar el contexto de Spring.  | Evita que se corten tareas pendientes al cerrar la app.                           |
    | `setAwaitTerminationSeconds(int)`              | Tiempo máximo (en segundos) para esperar la finalización de tareas al apagar la aplicación. | Si pasa este tiempo, los hilos se fuerzan a cerrar.                               |

- ¿Qué pasa con los hilos hijos? ¿Se reutilizan?

    Sí. Los hilos no se crean y destruyen por cada tarea. El flujo es así:

    1. Entran tareas nuevas.
    2. Se ejecutan en los core threads (hasta 5).
    3. Si todos están ocupados, se encolan (hasta 100 tareas en espera).
    4. Si la cola también se llena, se crean hilos extra hasta el máximo (maxPoolSize).
    5. Una vez un hilo termina una tarea, no se destruye: queda listo para la siguiente.

- Ejemplo práctico visual

    Supón esta configuración:
    - corePoolSize = 2
    - maxPoolSize = 4
    - queueCapacity = 3

    Y llegan 8 tareas asincrónicas al mismo tiempo:
    | Tarea | ¿Qué pasa?                                 |
    | ----- | ------------------------------------------ |
    | 1     | Se ejecuta en hilo 1 (core)                |
    | 2     | Se ejecuta en hilo 2 (core)                |
    | 3     | Se encola                                  |
    | 4     | Se encola                                  |
    | 5     | Se encola                                  |
    | 6     | No hay más capacidad en cola → crea hilo 3 |
    | 7     | Se ejecuta en hilo 4 (max reached)         |
    | 8     | Excepción (RejectedExecutionException)     |

- Y si una tarea falla?
    Si un método @Async lanza una excepción no capturada:

    - No rompe el hilo.
    - El hilo queda reutilizable para otra tarea.
    - Pero debes capturar errores (por eso puedes implementar AsyncUncaughtExceptionHandler).

# <div id='id4'/>
## 1.4. Hilos Virtuales

### ¿Qué son los hilos virtuales?

Los hilos virtuales son una nueva característica introducida oficialmente en Java 21 (estable) que permite crear miles o millones de hilos ligeros gestionados por la JVM (y no directamente por el sistema operativo).

- Son mapeados sobre un pequeño número de hilos del sistema operativo.
- La JVM los suspende y reanuda automáticamente cuando hay operaciones bloqueantes (como IO).
- No necesitas cambiar tu código a programación reactiva o usar @Async, ni gestionar pools.

### ¿Qué ventajas ofrecen?
| Ventaja                          | Descripción                                                 |
| -------------------------------- | ----------------------------------------------------------- |
| ✅ Creados casi instantáneamente  | No hay límite práctico de miles de hilos.                   |
| ✅ Consumen poca memoria          | Alrededor de **kilobytes**, no megabytes como los `Thread`. |
| ✅ Código sigue siendo bloqueante | Puedes seguir usando JDBC, `HttpClient`, etc.               |
| ✅ Más fáciles que WebFlux        | No necesitas aprender programación reactiva.                |

## Parte II. Transición hacia lo reactivo

# <div id='id5'/>
## 2.1. ¿Qué es programación reactiva?

> La programación reactiva es un paradigma de programación que se enfoca en manejar flujos de datos asíncronos y la propagación de cambios. En lugar de escribir código que ejecuta instrucciones paso a paso (como en la programación imperativa), en la programación reactiva defines cómo deben reaccionar tus aplicaciones a ciertos eventos o cambios de estado.

### Características principales

1. **Asincronía:** permite manejar tareas que toman tiempo (como peticiones a bases de datos o servicios web) sin bloquear el hilo principal.

2. **Flujos de datos (Streams):** los datos se modelan como flujos que pueden ser observados y transformados (como si fueran una secuencia de eventos en el tiempo)

### Ventajas
- Escalabilidad y eficiencia en aplicaciones con alta concurrencia.
- Código más declarativo y expresivo para manejar eventos, errores y asincronía.
- Mejor rendimiento en aplicaciones de tiempo real o intensivas en I/O.

# <div id='id6'/>
## 2.2. ¿Qué es Webflux?
> Spring WebFlux es un módulo del ecosistema Spring Framework diseñado para construir aplicaciones web reactivas, es decir, aplicaciones que manejan peticiones de forma asíncrona y no bloqueante.

### Características principales de WebFlux:

1. **No bloqueante y reactivo:** basado en el paradigma de programación reactiva usando Reactor, una implementación de la especificación Reactive Streams.

2. **Escalable:** al no bloquear los hilos, puede manejar muchas peticiones concurrentes con menos recursos, ideal para aplicaciones con alta carga o servicios que dependen de muchas llamadas a servicios externos.

3. **Soporte para R2DBC:** para acceso reactivo a bases de datos relacionales (como MySQL, PostgreSQL, H2, MariaDB, Microsoft SQL Server, Oracle Database, IBM Db2, CockroachDB, Apache Derby) permite conexión no bloqueante

### Conceptos generales

1. **¿Qué es un Mono?:** Mono<T> representa 0 o 1 elemento que será emitido en el futuro (de forma asíncrona y no bloqueante); Mono es ideal para flujos reactivos que devuelven un solo valor; Puedes encadenar todos estos métodos para construir pipelines potentes y controlados.
2. **¿Qué es un Flux?:** Flux<T> representa una secuencia reactiva de 0 a N elementos (puede ser vacía o infinita), se usa ampliamente en Spring WebFlux para manejar múltiples elementos de forma asíncrona y no bloqueante; Flux se usa cuando tienes varios elementos en tu flujo reactivo; Es común en streams de base de datos, respuestas de APIs, WebSockets, etc.

# <div id='id7'/>
## 2.3. Comparativo ExecutorService vs Webflux

Ejemplo Comparativo ExecutorService en Java vs Webflux, en un proyecto java con webflux puede crearse la siguiente clase para validar respuestas y comparar rendimiento. vamos a simular 100 peticiones, se usarán 3 hilos

- Resumen:
    - Con 3 hilos procesa 100 peticiones con espera de 0.3 segundos por cada hilo en aproximadamente 11 segundos
    - Con 10 hilos procesa 100 peticiones con espera de 0.3 segundos por cada hilo en aproximadamente 4 segundos
    - Webflux procesa 100 peticiones con espera de 0.3 segundos en 0.5 segundos

- Código de prueba

    ```java
    package co.com.microservice.aws;

    import java.util.concurrent.*;
    import reactor.core.publisher.Flux;
    import reactor.core.publisher.Mono;
    import java.time.Duration;

    public class RequestComparison {

        public static void main(String[] args) throws InterruptedException {
            runBlockingExample();
            runReactiveExample();
        }

        static void runBlockingExample() throws InterruptedException {
            System.out.println("---- Starting blocking execution ----");

            int totalRequests = 100;
            int threadPoolSize = 3;
            ExecutorService pool = Executors.newFixedThreadPool(threadPoolSize);

            long start = System.currentTimeMillis();
            CountDownLatch latch = new CountDownLatch(totalRequests);

            for (int i = 0; i < totalRequests; i++) {
                pool.submit(() -> {
                    try {
                        Thread.sleep(300); // Simulates blocking I/O
                    } catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                    }
                    latch.countDown();
                });
            }

            latch.await();
            long end = System.currentTimeMillis();
            System.out.println("Blocking total time: " + (end - start) + " ms");

            pool.shutdown();
            System.out.println("---- Finished blocking execution ----\n");
        }

        static void runReactiveExample() {
            System.out.println("---- Starting reactive execution ----");

            int totalRequests = 100;
            long start = System.currentTimeMillis();

            Flux.range(1, totalRequests)
                    .flatMap(i -> Mono.delay(Duration.ofMillis(300)))
                    .doOnComplete(() -> {
                        long end = System.currentTimeMillis();
                        System.out.println("Reactive total time: " + (end - start) + " ms");
                        System.out.println("---- Finished reactive execution ----");
                    })
                    .blockLast(); // Wait for all reactive flows to complete
        }
    }
    ```

- Resultado de ejecutar el código anterior:
    ```
    ---- Starting blocking execution ----
    Blocking total time: 10595 ms
    ---- Finished blocking execution ----

    ---- Starting reactive execution ----
    Reactive total time: 492 ms
    ---- Finished reactive execution ----
    ```

Un hilo (Thread) es una unidad de ejecución independiente dentro de un proceso. En Java, cada solicitud o tarea puede ejecutarse en su propio hilo. Los hilos tradicionales son parte del modelo de concurrencia imperativo y bloqueante, donde:

Cada operación que involucra IO (acceso a red, base de datos, disco, etc.) bloquea el hilo hasta que termine.

Para manejar múltiples peticiones concurrentes, se crean múltiples hilos, cada uno esperando su turno.

### ⚙️ Características de los hilos tradicionales en Java

| Característica         | Hilos en Java (servlets clásicos)        |
| ---------------------- | ---------------------------------------- |
| Modelo de ejecución    | Por cada solicitud, un hilo              |
| Manejo de concurrencia | Pool de hilos (por ejemplo, Tomcat)      |
| Consumo de recursos    | Alto (cada hilo ocupa memoria y CPU)     |
| Escalabilidad          | Limitada (cuello de botella con IO)      |
| Ejemplo clásico        | Spring MVC, servlets, ThreadPoolExecutor |
| Latencia frente a IO   | Alta (bloqueo mientras espera respuesta) |

### ⚡¿Qué propone el modelo reactivo de Spring WebFlux?

Spring WebFlux se basa en el modelo reactivo no bloqueante, usando internamente Reactor (Mono y Flux) y el estándar Reactive Streams. No asigna un hilo por solicitud, sino que:

Usa pocos hilos (event loop) para manejar muchas conexiones simultáneas.

No bloquea hilos en operaciones IO. En lugar de esperar, registra una función callback que se ejecuta cuando la respuesta esté lista.

Ideal para aplicaciones con altas cargas concurrentes y uso intensivo de IO.

### ⚙️ Características del modelo reactivo con WebFlux

| Característica       | Spring WebFlux (reactivo, no bloqueante)      |
| -------------------- | --------------------------------------------- |
| Modelo de ejecución  | Basado en eventos, sin bloqueo                |
| Hilos utilizados     | Pocos hilos (Netty event loops)               |
| Consumo de recursos  | Bajo, eficiente en memoria y CPU              |
| Escalabilidad        | Alta (decenas de miles de conexiones activas) |
| Ejemplo clásico      | Mono, Flux, WebClient, RouterFunction         |
| Latencia frente a IO | Baja (no bloquea, se suspende la operación)   |

### 🧪 Comparativo práctico

| Aspecto                     | Hilos tradicionales (Spring MVC) | Reactivo (Spring WebFlux)        |
| --------------------------- | -------------------------------- | -------------------------------- |
| Modelo                      | Imperativo, bloqueante           | Declarativo, no bloqueante       |
| Hilo por petición           | Sí                               | No                               |
| Escalabilidad               | Media                            | Alta                             |
| Manejo de IO lento (DB/API) | Bloquea el hilo                  | Libera el hilo (callback)        |
| Pool de hilos               | Requiere gran tamaño             | Tamaño pequeño, controlado       |
| Flujo de datos              | Paso a paso                      | Flujo reactivo (`Mono` / `Flux`) |
| Ideal para                  | CPU intensivo, lógica simple     | IO intensivo, muchas peticiones  |

### 🎯 Comparación visual (simplificada):

| Petición | Spring MVC (bloqueante)       | WebFlux (reactivo, no bloqueante)     |
| -------- | ----------------------------- | ------------------------------------- |
| 1        | Usa Hilo-1 → espera IO        | Usa Hilo-1 → libera → retoma al final |
| 2        | Usa Hilo-2 → espera DB        | Usa Hilo-2 → libera → retoma al final |
| 3        | Usa Hilo-3 → espera otra cosa | Usa Hilo-1 (reutilizado) → sigue      |


# <div id='id8'/>
## 2.4. Comparativo Async vs Webflux

### 🧵 @Async (ThreadPoolTaskExecutor)
Usa hilos reales (del sistema operativo) para ejecutar tareas en segundo plano. Los hilos son reutilizables, sí, pero limitados en número y pueden bloquearse (por ejemplo, si haces una llamada HTTP o accedes a una base de datos).

### ⚛️ Spring WebFlux
Usa un modelo reactivo basado en un loop de eventos, donde no se bloquea el hilo mientras espera I/O. Todo se ejecuta de forma no bloqueante y cooperativa usando Project Reactor (Mono, Flux). Por eso puede escalar muchísimo mejor con menos recursos.

### ¿Cuál es mejor?
| Escenario                                      | Recomendación                   |
| ---------------------------------------------- | ------------------------------- |
| Procesamiento simple o tareas en segundo plano | `@Async`                        |
| Alta concurrencia, muchos usuarios simultáneos | WebFlux                         |
| Llamadas que bloquean (base de datos, APIs)    | `@Async` con cuidado            |
| Comunicación con APIs reactivas o NoSQL        | WebFlux                         |
| Sistemas que ya están en Spring MVC            | `@Async` puede integrarse fácil |
| Aplicaciones reactivas de extremo a extremo    | WebFlux                         |

### Tabla comparativa
| Característica                  | `Thread` (puro)                      | `@Async` (Spring)                         | Spring WebFlux                              |
| ------------------------------- | ------------------------------------ | ----------------------------------------- | ------------------------------------------- |
| Tipo de programación            | Imperativa                           | Imperativa con asincronía controlada      | Reactiva, basada en flujos (`Mono`, `Flux`) |
| Requiere pool de hilos          | No (crea uno por tarea)              | Sí (gestión con `ThreadPoolTaskExecutor`) | Sí, pero usa pocos hilos (event-loop)       |
| Reutilización de hilos          | ❌ No                                 | ✅ Sí                                      | ✅ Sí (modelo no bloqueante)                 |
| Escalabilidad                   | ❌ Baja                               | ⚠️ Moderada                               | ✅ Muy alta                                  |
| Uso de memoria                  | ❌ Alto (muchos hilos = mucha RAM)    | ⚠️ Moderado                               | ✅ Eficiente                                 |
| Manejo de errores               | Manual                               | Spring lo gestiona con `AsyncHandler`     | Reactor lo gestiona (`onError...`)          |
| Integración con contexto Spring | ❌ Difícil                            | ✅ Total                                   | ✅ Total                                     |
| Bloqueo de hilos                | ✅ Sí (por ejemplo, `Thread.sleep()`) | ✅ Sí (si haces blocking I/O)              | ❌ No (todo debe ser no bloqueante)          |
| Curva de aprendizaje            | Fácil                                | Fácil                                     | Más compleja                                |
| Mejor para                      | Tareas sueltas, pruebas rápidas      | Tareas paralelas simples                  | Backends reactivos, sistemas escalables     |

### Tabla de usuarios concurrentes por modelo de hilos
| Modelo de concurrencia                 | Tipo de hilos                    | Soporta tareas bloqueantes     | Escalabilidad aproximada                     | Usuarios concurrentes (estimado) |
| -------------------------------------- | -------------------------------- | ------------------------------ | -------------------------------------------- | -------------------------------- |
| `Thread` (Java puro)                   | Un hilo por solicitud            | ✅ Sí                           | ❌ Muy baja (crea muchos hilos)               | 🔻 \~100–200                     |
| `@Async` con `ThreadPoolTaskExecutor`  | Hilos gestionados (pool)         | ✅ Sí                           | ⚠️ Media (pool limitado)                     | 🟡 \~300–800                     |
| Spring MVC (Servlet)                   | Un hilo por solicitud            | ✅ Sí                           | ⚠️ Media (depende del pool del servidor web) | 🟡 \~500–1000                    |
| Spring WebFlux                         | Event-loop (reactor, no bloquea) | ❌ No (requiere stack reactivo) | ✅ Alta (usa menos hilos)                     | 🟢 \~3000–10000+                 |
| WebFlux + stack completamente reactivo | Event-loop 100% no bloqueante    | ❌ No                           | ✅✅ Muy alta                                  | 🟢🟢 \~10000–100000+             |

# <div id='id9'/>
## 2.5. Comparativo Hilos, tecnologías e infrastructura

### Supuesto base de infraestructura
| Recurso | Valor aproximado  |
| ------ | --------------------- |
| CPU    | 2 vCPU                                     |
| RAM  | 4 GB                                       |
| SO  | Linux Ubuntu 22.04                         |
| Límite típico de hilos nativos | \~500–1000 (depende del SO y uso de stack) |

### Tabla de gasto estimado por modelo de hilos
| Modelo | RAM por hilo aprox. | Uso de CPU por hilo | Límite práctico de hilos | Observaciones clave   |
| -----  | -------- | ---------- | ------------------------ | ------------ |
| `Thread` (Java puro)      | 🟥 1 MB             | 🟨 Alta si hay trabajo activo            | 🔻 200–500               | Cada hilo es un recurso del SO; stack fijo grande.                                 |
| `@Async` con pool         | 🟨 \~512 KB         | 🟨 Similar al anterior                   | 🟡 300–800               | Menor RAM si se gestiona bien el pool, pero sigue usando hilos nativos.            |
| Spring MVC (servlet)      | 🟨 \~512 KB         | 🟨 Alta si bloquea (I/O)                 | 🟡 500–1000              | Un hilo por request, igual que `@Async` pero controlado por el contenedor servlet. |
| WebFlux (reactivo)        | 🟢 10–100 KB        | 🟩 Muy baja por solicitud                | 🟢 3000–10000+           | Usa pocos hilos para miles de conexiones (event loop).                             |
| Hilos virtuales (Java 21) | 🟢 10–50 KB         | 🟨 Baja si hay bloqueo (gestión interna) | 🟢🟢 100000+             | JVM suspende/reanuda el hilo virtual al detectar bloqueo. Muy eficientes.          |

### Conclusión final
| ¿Qué tan eficiente es?    | RAM         | CPU         | Escalable para muchas tareas | Comentario clave                                               |
| ------------------------- | ----------- | ----------- | ---------------------------- | -------------------------------------------------------------- |
| `Thread` (Java puro)      | ❌ Muy mala  | ❌ Alta      | ❌ No                         | No recomendable salvo para pruebas simples.                    |
| `@Async`                  | ⚠️ Moderada | ⚠️ Alta     | ⚠️ Limitado                  | Mejor que Thread, pero sigue limitado por recursos.            |
| Spring MVC (servlet)      | ⚠️ Moderada | ⚠️ Alta     | ⚠️ Regular                   | Bien para apps normales, pero escala limitado.                 |
| WebFlux                   | ✅ Muy buena | ✅ Muy baja  | ✅✅ Excelente                 | Ideal para I/O intensivo, APIs REST, servicios web escalables. |
| Hilos virtuales (Java 21) | ✅ Muy buena | ⚠️ Variable | ✅✅ Excelente                 | Ideal para lógica imperativa y escalar sin reactividad.        |

# <div id='id10'/>
## 2.6. Recomendaciones para elección al implementar hilos

### ✅ ¿Cuándo SÍ usar WebFlux?
| Escenario  | Justificación   |
| ----- | ----- |
| ✅ Alta concurrencia (miles de usuarios concurrentes)                    | WebFlux escala mejor con menos recursos.               |
| ✅ Todo tu stack es **no bloqueante** (ej. WebClient, R2DBC, Mongo, etc) | WebFlux brilla cuando nada bloquea los hilos.          |
| ✅ APIs reactivas o comunicación entre servicios asincrónica             | Puedes usar `Mono`/`Flux` de extremo a extremo.        |
| ✅ Necesitas streaming (SSE, WebSocket, backpressure, etc.)              | WebFlux lo gestiona nativamente.                       |
| ✅ Infraestructura con recursos limitados (RAM/CPU)                      | WebFlux consume menos memoria que MVC bajo alta carga. |


### 🚫 ¿Cuándo NO usar WebFlux?
| Escenario | Por qué evitarlo |
| --------- | --------------------- |
| ❌ Usas muchas librerías **bloqueantes** (JDBC, `RestTemplate`, etc.) | Bloqueas hilos del event-loop, pierdes ventajas del modelo. |
| ❌ Proyecto pequeño, pocos usuarios, y no hay problema de rendimiento | Spring MVC es más simple, fácil de mantener.                |
| ❌ Tu equipo no tiene experiencia con programación reactiva           | WebFlux puede introducir bugs difíciles de rastrear.        |
| ❌ Integración con herramientas que esperan `ServletRequest/Response` | WebFlux no usa servlet container clásico.                   |
| ❌ Tienes que mantener código legado en MVC                           | Mezclar WebFlux con MVC es muy complejo y no recomendado.   |

---

💡 Esta documentación fue elaborada con ayuda de ChatGPT, basado en mis consultas técnicas