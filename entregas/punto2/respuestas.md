# Punto 2 — Respuestas de entrevista

Resolver las preguntas de `entrevistas/preguntas-arquitecto-junior.md`.

### 1.

**Principio elegido: Responsabilidad Única (SRP).** Una clase debe tener un solo motivo para cambiar, es decir, debe responder a un solo interés del sistema.

**Caso en el que se viola.** En InvestigaPB sería fácil terminar con una clase así:

```java
class PropuestaService {
    void enviarAAval(Propuesta p) {
        if (p.getTitulo() == null) throw new IllegalArgumentException("Falta el título"); // validación
        p.setEstado("EN_AVAL");                                                           // regla de negocio
        jdbc.update("UPDATE propuesta SET estado = ? WHERE id = ?", "EN_AVAL", p.getId()); // SQL
        smtp.send(p.getDirector().getCorreo(), "Tiene una propuesta por avalar");          // correo
    }
}
```

Esa clase cambia si cambia la regla del aval, si cambia la tabla o si la universidad cambia el servidor de correo. Son tres motivos distintos en el mismo archivo, y además no se puede probar la regla sin tener base de datos y correo.

**Cómo corregirlo.** Se separa cada motivo en su propia pieza y el servicio solo coordina:

```java
class EnviarAAval {
    private final PropuestaRepository propuestas;   // sabe guardar
    private final Notificador notificador;          // sabe avisar

    void ejecutar(Long id) {
        Propuesta p = propuestas.buscar(id);
        p.enviarAAval();                 // la regla y el cambio de estado viven en Propuesta
        propuestas.guardar(p);
        notificador.avisarAlDirector(p);
    }
}
```

Ahora un cambio en el correo solo toca la implementación de `Notificador`.

### 2.

La inyección de dependencias consiste en que una clase **no crea** los objetos que necesita, sino que los **recibe desde afuera**, normalmente por el constructor. Quien los arma y los entrega es otro (un contenedor como Spring, o el `main`).

Sin inyección: `this.notificador = new NotificadorSmtp();` — la clase queda amarrada a SMTP.
Con inyección: `EnviarAAval(PropuestaRepository repo, Notificador notificador)` — la clase solo conoce la interfaz.

Escenarios donde conviene usarla:

- **Pruebas unitarias:** se le pasa un repositorio en memoria o un notificador falso y se prueba la regla sin base de datos ni correo.
- **Dependencias externas que pueden cambiar:** base de datos, correo, pasarela de pagos, proveedor de identidad.
- **Varias implementaciones según el ambiente:** en desarrollo un notificador que escribe en consola, en producción el correo real.
- **Arquitecturas por capas o hexagonal,** donde el dominio define la interfaz (puerto) y la infraestructura la implementa (adaptador).

No vale la pena para objetos simples sin comportamiento externo (un `ArrayList`, un objeto de valor como una fecha o un dinero); inyectar eso solo agrega ruido.

### 3.

- **Complejidad esencial:** la que trae el problema y no se puede quitar. En InvestigaPB es que una propuesta necesita el aval del director antes de llegar al comité, y que hay cinco estados con reglas de paso entre ellos. Cualquier solución tiene que resolver eso.
- **Complejidad accidental:** la que agregamos nosotros con las herramientas y decisiones que tomamos. No viene del problema y se podría evitar.

La distinción es de Fred Brooks ("No Silver Bullet"): la accidental se puede reducir con mejores decisiones; la esencial solo se puede organizar.

**Ejemplo de complejidad accidental por mala decisión de diseño.** Montar InvestigaPB con cinco microservicios (propuestas, avales, comité, usuarios, notificaciones), cada uno con su base de datos y una cola de mensajes entre ellos, para un sistema que usa una sola universidad y que maneja un flujo de tres pasos. De repente hay que resolver cosas que el negocio nunca pidió: qué pasa si el servicio de avales guardó pero el de propuestas no, cómo se rastrea un error entre cinco logs, cómo se despliegan cinco cosas. Un monolito bien separado en capas resuelve lo mismo sin esos problemas.

Otro ejemplo más pequeño: guardar el estado como texto libre y preguntar `if (estado.equals("EN_AVAL"))` en veinte lugares. El día que se agrega un estado hay que buscar los veinte.

### 4.

El modelo 4+1 de Philippe Kruchten dice que una arquitectura no se puede explicar con un solo diagrama, porque cada interesado necesita ver algo distinto. Propone cuatro vistas y una quinta que las une:

| Vista | Qué muestra | A quién le sirve | Diagramas típicos |
|-------|-------------|------------------|-------------------|
| **Lógica** | La funcionalidad: clases, módulos del dominio y sus relaciones | Usuarios finales, analistas | Clases, estados |
| **De procesos** | El comportamiento en ejecución: concurrencia, comunicación, rendimiento | Integradores, quienes cuidan el desempeño | Secuencia, actividad |
| **De desarrollo** (implementación) | Cómo se organiza el código: paquetes, capas, librerías | Programadores, líder técnico | Componentes, paquetes |
| **Física** (despliegue) | En qué máquinas corre cada cosa y cómo se conectan | Infraestructura, operaciones | Despliegue |
| **+1 Escenarios** | Unos pocos casos de uso importantes que recorren las otras cuatro | Todos | Casos de uso |

La vista de escenarios es el "+1" porque no agrega información nueva de estructura: sirve para descubrir los elementos de las otras vistas y para comprobar que juntas sí funcionan. Si un escenario como "el director devuelve una propuesta" no se puede recorrer por las cuatro vistas, falta algo en alguna.

En nuestro punto 1 pasó algo parecido: la secuencia sería parte de la vista de procesos y la capa de tecnología del ArchiMate se parece a la vista física.

### 5.

Strategy es un patrón de comportamiento que **encapsula una familia de algoritmos intercambiables detrás de una misma interfaz**, de modo que el objeto que los usa (el contexto) no sabe cuál está ejecutando y se le puede cambiar incluso en tiempo de ejecución.

Ejemplo: el comité evalúa distinto según la convocatoria.

```java
interface CriterioEvaluacion { Resultado evaluar(Propuesta p); }

class CriterioConvocatoriaInterna implements CriterioEvaluacion { ... }
class CriterioSemilleros implements CriterioEvaluacion { ... }

class EvaluarPropuesta {
    private final CriterioEvaluacion criterio;      // se recibe, no se decide aquí
    Resultado ejecutar(Propuesta p) { return criterio.evaluar(p); }
}
```

**Cuándo usarlo:** cuando hay varias formas de hacer lo mismo, cuando esas formas van a crecer o cambiar por separado, o cuando la misma cadena de `if` aparece repetida en varios métodos.

**Ventajas frente a muchos `if/else` o `switch`:**

- Agregar una variante es crear una clase nueva, sin tocar el código que ya funciona (principio abierto/cerrado).
- Cada algoritmo se prueba solo, sin recorrer todas las ramas.
- La clase que lo usa queda corta y no cambia cada vez que aparece un caso.
- Se evita que el mismo `switch` quede copiado en varios sitios y que alguno se olvide al agregar un caso.

No conviene si solo hay dos casos simples que no van a cambiar: ahí un `if` es más claro que tres clases.

### 6.

Los dos envuelven código ajeno, pero con propósitos distintos:

| | Adapter | Facade |
|---|---------|--------|
| **Problema que resuelve** | La interfaz que existe **no es compatible** con la que mi código espera | El subsistema es **complicado** de usar |
| **Qué hace** | Traduce una interfaz a otra | Ofrece una entrada simple a muchas clases |
| **Quién define la interfaz** | Mi aplicación (la que el cliente ya espera) | La fachada inventa una nueva, más simple |
| **Cuántos objetos envuelve** | Normalmente uno | Varios |

**Para integrar un proveedor externo elegiríamos Adapter.** Mi aplicación define su propia interfaz con sus propias palabras, por ejemplo `Notificador.avisarCambioDeEstado(propuesta)`, y el adaptador `NotificadorCorreoInstitucional` la traduce a lo que pide el proveedor (servidor SMTP, formato del mensaje, credenciales, errores). Las razones:

1. El dominio no depende del proveedor. Si la universidad cambia de servicio de correo, se escribe otro adaptador y el resto no se toca.
2. En pruebas se reemplaza por un adaptador falso.
3. Los errores y tipos del proveedor no se riegan por toda la aplicación; se convierten en el borde.

Es la misma idea de puertos y adaptadores de la arquitectura hexagonal.

Facade tendría sentido como complemento: si el SDK del proveedor exige diez pasos para hacer un pago, se puede hacer una fachada que los junte, y el adaptador usa esa fachada por dentro. Pero la fachada sola no protege del cambio de proveedor, porque su interfaz sigue hablando en los términos del proveedor.
