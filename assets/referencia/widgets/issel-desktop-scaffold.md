# IsselDesktopScaffold

Shell que combina sidebar, caption y contenido con adaptación al ancho.

**Categoría:** Escritorio. **Uso:** Composición global de una herramienta de escritorio.

Importa el barrel público y Flutter Material. [Código fuente](https://github.com/IsselCode/issel_code_widgets/blob/main/lib/src/desktop/issel_desktop_scaffold.dart).

## Constructor

Esta firma corresponde al código fuente, incluyendo nulabilidad y defaults; las condiciones y el comportamiento se explican debajo.

```dart
const IsselDesktopScaffold({
    super.key,
    required this.caption,
    required this.child,
    this.sidebar,
    this.sidebarOpen = false,
    this.onSidebarClose,
    this.edgeToEdge = false,
    this.config = const IsselDesktopConfig(),
  })
```

## Propiedades

“Requerido” significa que debes pasar el argumento, incluso cuando su tipo admite `null`. Los valores `null` de color suelen delegar al tema; consulta las notas para el rol efectivo.

| Parámetro | Tipo | Requerido | Default | Descripción |
| --- | --- | --- | --- | --- |
| `key` | `Key?` | No | `null` | Identidad del widget en el árbol Flutter. |
| `caption` | `Widget` | Sí | `—` | Barra superior; usa `config.captionHeight` en el modo normal. |
| `child` | `Widget` | Sí | `—` | Área de contenido; en modo normal queda debajo de la caption. |
| `sidebar` | `Widget?` | No | `null` | Menú lateral opcional; suele componerse con `IsselNavigationPane`. |
| `sidebarOpen` | `bool` | No | `false` | Estado de apertura controlado por la app. Requiere que se suministre `sidebar`. |
| `onSidebarClose` | `VoidCallback?` | No | `null` | Solicita el cierre al pulsar el botón en modo ancho o la barrera en modo superpuesto. |
| `edgeToEdge` | `bool` | No | `false` | Extiende el contenido a toda la ventana, superpone la caption en la parte superior y omite el sidebar y la barrera. |
| `config` | `IsselDesktopConfig` | No | `const IsselDesktopConfig()` | Define ancho del sidebar, altura de caption, breakpoint y duración de animación. |

## Ejemplo

Este archivo define una función que devuelve el widget. Llámala desde `build` con tus datos/callbacks, y conserva el estado y los recursos en su dueño. No ejecuta callbacks ficticios.

<!-- dart-file: lib/doc_samples/issel_desktop_scaffold_example.dart -->
```dart
import 'package:flutter/material.dart';
import 'package:issel_code_widgets/issel_code_widgets.dart';

Widget desktopScaffoldExample(
  Widget content,
  Widget sidebar,
  bool open,
  VoidCallback onClose,
) =>
    IsselDesktopScaffold(
      caption: const IsselDesktopCaption(title: Text('Inventario')),
      sidebar: sidebar,
      sidebarOpen: open,
      onSidebarClose: onClose,
      child: content,
    );
```

## Comportamiento y límites

- El padre necesita ancho y alto finitos. El modo normal reserva `config.captionHeight` una vez.
- En ancho igual o mayor a `sidebarBreakpoint`, el sidebar abierto reduce el ancho del contenido. El panel anima su ancho con `config.animationDuration` y `Curves.easeOutCubic`.
- Por debajo del breakpoint, el sidebar se superpone al contenido bajo la caption y su ancho queda limitado al de la ventana. `ModalBarrier` recibe el callback de cierre si existe.
- Cambia `sidebarOpen` al atender `onSidebarClose`. La selección de un destino y la apertura del panel son estados de la app.
- Con `edgeToEdge`, deja libre de controles interactivos el área que cubre la caption.
- Configura la misma altura en caption y config. El menú y las rutas del producto siguen siendo responsabilidad de la app.

Consulta los ejemplos de [shell adaptable y drawer en Windows](../../guia/07-escritorio.md).
