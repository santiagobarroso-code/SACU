# SACU · Documentación técnica

[← Volver al README](../README.es.md) · [English version](DOCUMENTATION.md)

## Módulos

- **App Android (Kotlin):** el alumno inicia sesión con su matrícula, consulta el menú, arma su carrito, paga con una tarjeta de prueba y sigue su pedido.
- **Panel de cocina (Python + CustomTkinter):** recibe los pedidos en tiempo real, los marca como listos, recogidos o cancelados, y calcula el tiempo de espera.

Los dos se comunican solo a través de **Cloud Firestore**; no hay servidor propio.

```
App Android  ⇄  Firebase Auth + Cloud Firestore  ⇄  Panel de cocina
```

## Flujo de un pedido

```
1. El alumno inicia sesión con su matrícula (solo matrículas autorizadas).
2. Consulta el menú (Desayunos y Comidas) y agrega productos al carrito.
3. Paga con una tarjeta de prueba guardada en su perfil.
4. El pedido se crea en Firestore y recibe un número de turno.
5. El panel de cocina lo recibe al instante.
6. La cocina lo marca como LISTO → la app avisa al alumno con una notificación.
7. Al entregarlo, la cocina lo marca como RECOGIDO (o CANCELADO, con un motivo).
```

Estados del pedido: `PENDIENTE` / `EN_PREPARACION` → `LISTO` → `RECOGIDO` (o `CANCELADO`).

## Tiempo de espera

El panel calcula el tiempo estimado con un modelo de colas sencillo y lo publica en `global_state/current` para que la app lo muestre:

```
W = (L + 1) / μ      L = pedidos pendientes,  μ = 0.5 pedidos por minuto
```

## Inicio de sesión

- El alumno escribe su **matrícula** y una contraseña.
- La app solo deja entrar si la matrícula existe en `usuarios_autorizados`.
- Internamente se usa el correo `{matrícula}@sacu.udlap.mx` en Firebase Auth. Si la cuenta no existe, se crea en el primer inicio de sesión.

## Pagos (simulados)

No hay pasarela de pago real. La app usa **tarjetas virtuales** guardadas en Firestore (`tarjetas_virtuales`), que se crean solas al abrir la app:

| Número | Resultado |
|---|---|
| `4242 4242 4242 4242` | Aprobada (saldo de $1,000) |
| `4000 0000 0000 0002` | Sin fondos |
| `4000 0000 0000 9995` | Declinada |

Al agregar una tarjeta se hace un cargo de verificación de $10 que se devuelve enseguida. Cada movimiento queda en `transacciones`.

## Datos en Firestore

| Colección | Contenido |
|---|---|
| `usuarios_autorizados/{matrícula}` | `nombre`, `tipo` (por ejemplo, `estudiante`) |
| `usuarios/{uid}` | Perfil del alumno |
| `productos` | `nombre`, `descripcion`, `precio`, `categoria` (`Desayunos` o `Comidas`), `disponible`, `imagen_url` |
| `pedidos` | `usuario_id`, `nombre_usuario`, `matricula`, `estado`, `total`, `numero_fila`, `tiempo_estimado`, `fecha`, `productos` |
| `notificaciones` | Avisos de pedido listo o cancelado |
| `tarjetas_virtuales` | `saldo`, `activa` |
| `transacciones` | `usuario_id`, `terminacion`, `monto`, `tipo`, `estado`, `motivo`, `timestamp` |
| `global_state/current` | Turno actual y tiempo de espera que publica el panel |

## Datos de prueba

1. En `usuarios_autorizados`, crea un documento con una matrícula inventada como ID (por ejemplo, `000001`) y los campos `nombre` y `tipo: "estudiante"`.
2. En `productos`, crea algunos productos con `categoria` exactamente `Desayunos` o `Comidas`, `disponible: true` y un `imagen_url`.
3. En la app, entra con la matrícula `000001` y cualquier contraseña de 6 caracteres o más: la cuenta se crea sola.
4. Agrega la tarjeta `4242 4242 4242 4242` y haz un pedido.

## Estructura

```
SACU/
├── app/src/main/java/com/example/sacu/
│   ├── MainActivity.kt                Inicio de sesión con matrícula
│   ├── Home.kt                        Menú, turno y tiempo de espera
│   ├── Carrito.kt, Pagar.kt           Carrito y pago
│   ├── AgregarTarjeta.kt              Métodos de pago
│   ├── Notificaciones.kt, Detalles.kt Avisos y detalle del pedido
│   ├── OrderStateManager.kt           Seguimiento del estado del pedido
│   ├── *NotificationManager.kt        Notificaciones locales
│   ├── model/                         Producto, Pedido, Usuario…
│   ├── repository/                    FirestoreRepository
│   └── adapter/                       Adapters de RecyclerView
└── panel-cocina/
    ├── main.py                        Panel de cocina
    ├── requirements.txt
    └── panelexe.bat                   Crea el entorno virtual y abre el panel (Windows)
```

## Configuración

**App**
1. Crea un proyecto en Firebase y activa **Authentication** (correo/contraseña) y **Cloud Firestore**.
2. Registra la app con el paquete `com.example.sacu` y pon `google-services.json` en `app/` (está en el `.gitignore`).
3. Abre el proyecto en Android Studio, sincroniza Gradle y córrela.

**Panel de cocina**
1. En Firebase → ⚙️ Configuración → **Cuentas de servicio** → **Generar nueva clave privada**.
2. Guárdala como `panel-cocina/serviceAccountKey.json`. **Es secreta y nunca se sube a git** (ya está en el `.gitignore`).
3. Ejecuta:

   ```bash
   cd panel-cocina
   python -m venv .venv
   .venv\Scripts\activate          # macOS / Linux: source .venv/bin/activate
   python -m pip install -r requirements.txt
   python main.py
   ```

   En Windows también puedes usar `panelexe.bat`, que hace todo lo anterior (usa Python 3.11).
