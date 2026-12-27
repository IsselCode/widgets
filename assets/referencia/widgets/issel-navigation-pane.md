# IsselNavigationPane

Menú lateral con selección controlada, destinos desplazables y slots.

**Categoría:** Escritorio. **Uso:** Destinos principales del shell y acciones globales reales.

Importa el barrel público y Flutter Material. [Código fuente](https://github.com/IsselCode/issel_code_widgets/blob/main/lib/src/desktop/issel_navigation_pane.dart).

## Constructor

Esta firma corresponde al código fuente, incluyendo nulabilidad y defaults; las condiciones y el comportamiento se explican debajo.

```dart
const IsselNavigationPane({
    super.key,
    required this.items,
    required this.selectedId,
    required this.onSelected,
    this.header,
    this.footer,
    this.width = 190,
  })
```

## Propiedades

“Requerido” significa que debes pasar el argumento, incluso cuando su tipo admite `null`. Los valores `null` de color suelen delegar al tema; consulta las notas para el rol efectivo.

| Parámetro | Tipo | Requerido | Default | Descripción |
| --- | --- | --- | --- | --- |
| `key` | `Key?` | No | `null` | Identidad del widget en el árbol Flutter. |
| `items` | `List<IsselNavigationItem>` | Sí | `—` | Destinos del menú. Usa un id estable y distinto para cada destino. |
| `selectedId` | `String?` | Sí | `—` | Id que se resalta. Pasa `null` para dejar el menú sin selección. |
| `onSelected` | `ValueChanged<String>` | Sí | `—` | Entrega el id pulsado, incluso si ya estaba seleccionado. |
| `header` | `Widget?` | No | `null` | Contenido fijo por encima de la lista, como la marca. |
| `footer` | `Widget?` | No | `null` | Contenido fijo al pie, como una acción de sesión. |
| `width` | `double` | No | `190` | Ancho solicitado en píxeles lógicos. Debe ser positivo. |

## Ejemplo

Este archivo define una función que devuelve el widget. Llámala desde `build` con tus datos/callbacks, y conserva el estado y los recursos en su dueño. No ejecuta callbacks ficticios.

<!-- dart-file: lib/doc_samples/issel_navigation_pane_example.dart -->
```dart
import 'package:flutter/material.dart';
import 'package:issel_code_widgets/issel_code_widgets.dart';

Widget navigationPaneExample(
        String? selectedId, ValueChanged<String> onSelected) =>
    IsselNavigationPane(
      selectedId: selectedId,
      items: const [
        IsselNavigationItem(
            id: 'home', label: 'Inicio', icon: Icons.home_outlined),
        IsselNavigationItem(
            id: 'products',
            label: 'Productos',
            icon: Icons.inventory_2_outlined),
      ],
      onSelected: onSelected,
    );
```

## Comportamiento y límites

- Cada `IsselNavigationItem` contiene `id`, `label`, `icon` y `enabled`. Con `enabled: false`, el destino deja de recibir pulsaciones.
- Actualiza `selectedId` a partir del estado de navegación o del índice de sección. La app interpreta `onSelected` y decide si hay un cambio de ruta o un cierre de panel.
- La lista de destinos se desplaza y necesita alto finito. Haz coincidir `width` con `config.sidebarWidth` cuando el panel se use en `IsselDesktopScaffold`.
- La selección utiliza `primary` y `onPrimary`. Las demás opciones son transparentes sobre `surface`.

Consulta cómo sincronizar la selección en la [guía de navegación](../../guia/06-navegacion.md) y cómo integrar el [drawer en Windows](../../guia/07-escritorio.md#drawer-en-windows).
