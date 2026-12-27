# Navegación con IsselNavigationService

Abre el detalle de un registro y vuelve a su sección. También puedes abrir un selector y recuperar el resultado en el formulario que lo pidió, o llevar a la persona a la pantalla de acceso al cerrar sesión. La barra y el menú pueden reflejar en qué sección está. [Menú de escritorio](07-escritorio.md#drawer-en-windows)

## Conectar el servicio

`IsselNavigationService` encapsula la pila imperativa de `Navigator` mediante una clave estable. Reutiliza `IsselAppController.navigation` desde presentación y asigna `app.navigation.navigatorKey` a `MaterialApp.navigatorKey`. Consulta la [primera app](../ejemplos/01-primera-app.md).

También puedes construir un servicio directamente si tu composición lo requiere:

```dart
final navigation = IsselNavigationService();

// En la raíz:
MaterialApp(
  navigatorKey: navigation.navigatorKey,
  home: const HomeView(),
)
```

`isReady` es `true` cuando `navigatorKey.currentState` no es `null`; es decir, cuando el `Navigator` al que conectaste la clave ya está montado en el árbol de widgets. Antes de montar `MaterialApp` o si la clave no está conectada, vale `false`. Esta señal solo confirma que el `Navigator` está disponible: `canGoBack` puede seguir siendo `false` cuando estás en la ruta raíz. Si llamas a una operación de navegación antes del montaje, el servicio lanza `StateError`; no guarda ni descarta la acción para ejecutarla después. El servicio se crea por instancia, no es un singleton global y no registra destinos: tu aplicación decide qué `Widget` o `Route` empujar.

## Operaciones

| API | Comportamiento |
| --- | --- |
| `isReady` | `bool` de solo lectura; es `true` cuando `navigatorKey.currentState` ya está disponible porque el `Navigator` está montado. |
| `navigateTo<T>(Widget page, ...)` | Push de `MaterialPageRoute<T>`; Future del resultado al cerrar. |
| `pushRoute<T>(Route<T> route)` | Push de una ruta creada por la app, con transición propia. |
| `pushReplacement<T, TO>(Widget page, result: ...)` | Sustituye la ruta; `TO` es el resultado de la anterior y `T` el de la nueva. |
| `pushAndRemoveUntil<T>(Widget page, predicate: ...)` | Push y eliminación según predicado; por defecto limpia toda la pila anterior. |
| `popUntilRoute(String name)` | Retrocede hasta nombre de ruta; conserva la raíz si no lo encuentra. |
| `popUntilWidget(Type type)` | Busca el nombre derivado del tipo; no una identidad de objeto Widget. |
| `goBack<T>([T? result])` | Solicita retroceso con `maybePop`; respeta `PopScope`. |
| `canGoBack` | Lee `NavigatorState.canPop()` y vale `false` antes de montar el navegador. Incluye el historial local de la ruta. |

Las operaciones que crean `MaterialPageRoute` admiten `settings` y `fullscreenDialog`. Si no envías nombre, el servicio usa `page.runtimeType.toString()`. Define nombres explícitos para identificar secciones y detalles. Conserva el id de la sección en los metadatos de sus detalles, por ejemplo en `RouteSettings.arguments`. Con un nombre explícito, usa `popUntilRoute(nombre)` para volver a ese destino.

## Resultado tipado completo

El archivo siguiente contiene una página de selección y una vista que recibe su resultado. Usa el servicio de la raíz; muestra `TypedNavigationExample(navigation: app.navigation)` como contenido de una ruta montada.

<!-- dart-file: lib/commons/widgets/typed_navigation_example.dart -->
```dart
import 'package:flutter/material.dart';
import 'package:issel_code_widgets/issel_code_widgets.dart';

class TypedNavigationExample extends StatefulWidget {
  const TypedNavigationExample({super.key, required this.navigation});

  final IsselNavigationService navigation;

  @override
  State<TypedNavigationExample> createState() => _TypedNavigationExampleState();
}

class _TypedNavigationExampleState extends State<TypedNavigationExample> {
  String? _selection;

  @override
  Widget build(BuildContext context) => Column(
        mainAxisSize: MainAxisSize.min,
        crossAxisAlignment: CrossAxisAlignment.stretch,
        children: [
          Text(_selection ?? 'Sin selección'),
          const SizedBox(height: 12),
          IsselButton(text: 'Elegir categoría', onTap: _select),
        ],
      );

  Future<void> _select() async {
    final result = await widget.navigation.navigateTo<String>(
      CategorySelectionView(navigation: widget.navigation),
      settings: const RouteSettings(name: '/categories/select'),
    );
    if (!mounted || result == null) return;
    setState(() => _selection = result);
  }
}

class CategorySelectionView extends StatelessWidget {
  const CategorySelectionView({super.key, required this.navigation});

  final IsselNavigationService navigation;

  @override
  Widget build(BuildContext context) => Scaffold(
        appBar: AppBar(title: const Text('Categoría')),
        body: Padding(
          padding: const EdgeInsets.all(24),
          child: IsselButton(
            text: 'Seleccionar herramientas',
            onTap: () async {
              await navigation.goBack<String>('Herramientas');
            },
          ),
        ),
      );
}
```

El Future del push se completa al cerrar la ruta, no al terminar la transición de entrada. Una salida sin selección devuelve `null`. La vista caller comprueba `mounted` antes de actualizar su estado.

## Reemplazar y limpiar la pila

```dart
// Presentación; nextView es el Widget de destino:
navigation.pushReplacement<String, int>(nextView, result: 42);

// Tras cerrar sesión, loginView es la vista real del producto:
navigation.pushAndRemoveUntil<void>(
  loginView,
  settings: const RouteSettings(name: '/login'),
);

// Conservar una sección nombrada:
navigation.pushAndRemoveUntil<void>(
  detailView,
  predicate: (route) => route.settings.name == '/customers',
);
```

Al limpiar toda la pila, la nueva ruta pasa a ser la raíz. Con esa sola ruta y sin historial local, `goBack` devuelve `false`. Ejecuta las tareas que deban suceder mientras la ruta permanece abierta sin esperar el futuro de navegación, que se completa al cerrarla.

## Retroceso y bloqueos

`goBack` comprueba `canPop()` y, si es posible, solicita el retroceso mediante `maybePop()`. Al devolver `true`, la solicitud quedó atendida. Un `PopScope(canPop: false)` puede atenderla y conservar la ruta. Para confirmar la salida con cambios pendientes, combina `goBack()` con el `PopScope` de la vista. Reserva `popUntilRoute` para saltos de pila deliberados, ya que Flutter implementa `popUntil` mediante llamadas a `pop()`.

Un `Drawer` de Flutter abierto añade historial local. En ese caso, `canGoBack` puede ser `true` en la raíz y `goBack()` puede cerrar sólo el drawer. En móvil, muestra el control de menú en la raíz y Volver en una ruta secundaria. En escritorio, decide el control de la barra según el tipo de ruta y el estado del sidebar. Consulta [Drawer en Windows](07-escritorio.md#drawer-en-windows).

## Router, selección y URLs

`onSelected` entrega el id elegido a la app. La ruta activa determina `selectedId` y los breadcrumbs. Con `Navigator`, registra un `NavigatorObserver` estable en `MaterialApp.navigatorObservers` y usa `didChangeTop` para leer `RouteSettings` tras abrir, cerrar o reemplazar una ruta. Actualiza la sección al cambiar la página y conserva la selección cuando se abre un diálogo sobre ella. Consulta [`IsselNavigationPane`](../referencia/widgets/issel-navigation-pane.md).

<!-- dart-file: lib/doc_samples/navigation_page_observer.dart -->
```dart
import 'package:flutter/material.dart';

class NavigationPageObserver extends NavigatorObserver {
  NavigationPageObserver(this.onPageChanged);

  final ValueChanged<RouteSettings> onPageChanged;

  @override
  void didChangeTop(Route<dynamic> topRoute, Route<dynamic>? previousTopRoute) {
    if (topRoute is PageRoute<dynamic>) {
      onPageChanged(topRoute.settings);
    }
  }
}
```

El observador entrega los metadatos de la página al shell. Si el callback va a reconstruir el shell durante el montaje del navegador, aplaza el cambio con `WidgetsBinding.instance.addPostFrameCallback` y comprueba `mounted` antes de llamar a `setState`.

Cuando necesites URLs, deep links o pila declarativa, conserva o elige el router adecuado al producto. `IsselNavigationService` no ofrece enrutamiento web ni parseo de URLs. La [guía oficial de navegación Flutter](https://docs.flutter.dev/ui/navigation) explica la elección entre Navigator y Router.

Navegación y Widgets pertenecen a presentación/composición. El controlador devuelve resultados del negocio; dominio y repositorios no reciben destinos ni `BuildContext`.
