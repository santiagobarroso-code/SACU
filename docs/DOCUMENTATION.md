# SACU · Technical documentation

[← Back to README](../README.md) · [Versión en español](DOCUMENTACION.md)

## Modules

- **Android app (Kotlin):** the student signs in with their student ID, checks the menu, fills the cart, pays with a test card and follows the order.
- **Kitchen panel (Python + CustomTkinter):** receives orders in real time, marks them as ready, picked up or canceled, and calculates the wait time.

They only talk through **Cloud Firestore**; there is no own server.

```
Android app  ⇄  Firebase Auth + Cloud Firestore  ⇄  Kitchen panel
```

## Order flow

```
1. The student signs in with their student ID (only authorized IDs).
2. Checks the menu (Desayunos and Comidas) and adds products to the cart.
3. Pays with a test card saved in their profile.
4. The order is created in Firestore and gets a turn number.
5. The kitchen panel receives it right away.
6. The kitchen marks it as LISTO (ready) → the app alerts the student with a notification.
7. On delivery, the kitchen marks it as RECOGIDO (picked up), or CANCELADO with a reason.
```

Order states: `PENDIENTE` / `EN_PREPARACION` → `LISTO` → `RECOGIDO` (or `CANCELADO`).

## Wait time

The panel calculates the estimated time with a simple queuing model and publishes it in `global_state/current` so the app can show it:

```
W = (L + 1) / μ      L = pending orders,  μ = 0.5 orders per minute
```

## Sign in

- The student types their **student ID** and a password.
- The app only lets them in if the ID exists in `usuarios_autorizados`.
- Inside Firebase Auth, the email `{studentId}@sacu.udlap.mx` is used. If the account does not exist, it is created on the first sign-in.

## Payments (simulated)

There is no real payment gateway. The app uses **virtual cards** stored in Firestore (`tarjetas_virtuales`), created automatically when the app opens:

| Number | Result |
|---|---|
| `4242 4242 4242 4242` | Approved (balance of $1,000) |
| `4000 0000 0000 0002` | No funds |
| `4000 0000 0000 9995` | Declined |

When a card is added, a $10 verification charge is made and refunded right away. Every movement is saved in `transacciones`.

## Data in Firestore

| Collection | Content |
|---|---|
| `usuarios_autorizados/{studentId}` | `nombre`, `tipo` (for example, `estudiante`) |
| `usuarios/{uid}` | Student profile |
| `productos` | `nombre`, `descripcion`, `precio`, `categoria` (`Desayunos` or `Comidas`), `disponible`, `imagen_url` |
| `pedidos` | `usuario_id`, `nombre_usuario`, `matricula`, `estado`, `total`, `numero_fila`, `tiempo_estimado`, `fecha`, `productos` |
| `notificaciones` | Order ready or canceled alerts |
| `tarjetas_virtuales` | `saldo`, `activa` |
| `transacciones` | `usuario_id`, `terminacion`, `monto`, `tipo`, `estado`, `motivo`, `timestamp` |
| `global_state/current` | Current turn and wait time published by the panel |

## Test data

1. In `usuarios_autorizados`, create a document with a made-up student ID as its ID (for example, `000001`) and the fields `nombre` and `tipo: "estudiante"`.
2. In `productos`, create some products with `categoria` exactly `Desayunos` or `Comidas`, `disponible: true` and an `imagen_url`.
3. In the app, sign in with the ID `000001` and any password of 6 or more characters: the account is created automatically.
4. Add the card `4242 4242 4242 4242` and place an order.

## Structure

```
SACU/
├── app/src/main/java/com/example/sacu/
│   ├── MainActivity.kt                Sign in with student ID
│   ├── Home.kt                        Menu, turn and wait time
│   ├── Carrito.kt, Pagar.kt           Cart and payment
│   ├── AgregarTarjeta.kt              Payment methods
│   ├── Notificaciones.kt, Detalles.kt Alerts and order detail
│   ├── OrderStateManager.kt           Order status tracking
│   ├── *NotificationManager.kt        Local notifications
│   ├── model/                         Producto, Pedido, Usuario…
│   ├── repository/                    FirestoreRepository
│   └── adapter/                       RecyclerView adapters
└── panel-cocina/
    ├── main.py                        Kitchen panel
    ├── requirements.txt
    └── panelexe.bat                   Creates the virtual environment and opens the panel (Windows)
```

## Setup

**App**
1. Create a Firebase project and turn on **Authentication** (email/password) and **Cloud Firestore**.
2. Register the app with the package `com.example.sacu` and put `google-services.json` in `app/` (it is in `.gitignore`).
3. Open the project in Android Studio, sync Gradle and run it.

**Kitchen panel**
1. In Firebase → ⚙️ Settings → **Service accounts** → **Generate new private key**.
2. Save it as `panel-cocina/serviceAccountKey.json`. **It is secret and is never pushed to git** (it is already in `.gitignore`).
3. Run:

   ```bash
   cd panel-cocina
   python -m venv .venv
   .venv\Scripts\activate          # macOS / Linux: source .venv/bin/activate
   python -m pip install -r requirements.txt
   python main.py
   ```

   On Windows you can also use `panelexe.bat`, which does all of the above (it uses Python 3.11).
