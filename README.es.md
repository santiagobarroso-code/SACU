# SACU · Sistema de Automatización de Cafetería Universitaria

[English](README.md) · **Español** · [📄 Ver documentación técnica](docs/DOCUMENTACION.md)

SACU es un sistema de pedidos para la cafetería de la UDLAP. Los alumnos piden y pagan desde una app Android, reciben un número de turno y ven el tiempo de espera; la cocina recibe los pedidos en tiempo real en un panel de escritorio.

Proyecto académico en equipo para la materia Diseño y Gestión de Sistemas, UDLAP (enero – abril 2026).

![Inicio de sesión, menú, carrito y resumen del pedido](docs/screenshots/01.webp)

![Pago procesado, notificaciones, detalle del pedido y métodos de pago](docs/screenshots/02.webp)

## Tecnología

**App:** Kotlin · Firebase Authentication · Cloud Firestore · notificaciones locales
**Panel de cocina:** Python · CustomTkinter · firebase-admin

## Cómo correrlo

1. Crea un proyecto en Firebase con **Authentication** (correo/contraseña) y **Cloud Firestore**.
2. **App:** registra la app con el paquete `com.example.sacu`, pon tu `google-services.json` en `app/` y córrela desde Android Studio.
3. **Panel:** descarga la llave de la cuenta de servicio como `panel-cocina/serviceAccountKey.json` y ejecuta:

   ```bash
   cd panel-cocina
   python -m pip install -r requirements.txt
   python main.py
   ```

Los datos de prueba (matrículas, productos y tarjetas) están en la [documentación técnica](docs/DOCUMENTACION.md).

## Equipo

Proyecto en equipo. Repositorio original: [KD08GG/SACU](https://github.com/KD08GG/SACU).

- **Santiago Barroso:** frontend de la app Android, integración con Firebase y pruebas de las pantallas. · [Portafolio](https://santiagobarroso-code.github.io/projects/sacu)

---

© 2026 Equipo de SACU. Todos los derechos reservados. Este código se comparte solo como muestra de trabajo.
