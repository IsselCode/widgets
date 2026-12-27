# Escritorio y adaptación móvil

Organiza tu aplicación en secciones como Productos, Movimientos y Configuración. Resalta la sección activa y muestra dónde está la persona en la barra superior. Puedes mantener el menú visible mientras cambia de sección o cerrarlo para dejar más espacio al contenido.

## Drawer en Windows

En una ventana amplia, el menú puede quedar anclado junto al contenido. Por ejemplo, puedes recorrer el inventario mientras tienes visibles las demás secciones.

![En una ventana amplia, el menú de Inventario queda junto a la tabla y resalta Productos.](../images/escritorio-menu-anclado.png)

En una ventana estrecha, el menú puede abrirse sobre el contenido debajo de la barra. Puedes mantenerlo abierto al cambiar de sección y ofrecer el cierre al tocar fuera.

![En una ventana estrecha, el menú de Inventario se superpone a la tabla y conserva Productos seleccionado.](../images/escritorio-menu-superpuesto.png)

### Abrir un detalle y volver

Desde Productos puedes abrir el detalle de un artículo y ofrecer **Volver** en la barra. Al regresar al listado, Productos vuelve a ser la página visible, con su selección y su ruta en la barra. La app puede conservar el estado de apertura del menú durante ese recorrido.

En un teléfono puedes usar el menú deslizable de Flutter para elegir una sección y cerrarlo al seleccionar. La pantalla adapta el contenido al ancho disponible.

## Integrar el shell

Consulta la composición que más se acerque a tu app. El [shell adaptable](#shell-reutilizable-completo) incluye un menú para escritorio y móvil. La [integración con rutas](#mantener-la-barra-al-navegar) mantiene la barra al cambiar de pantalla.

### Tres responsabilidades visuales

| Zona | Contenido |
| --- | --- |
| Barra global | Marca o breadcrumbs, menú, tema, acciones globales y controles de ventana. |
| Menú lateral | Destinos, selección real, header/footer y cierre. |
| Vista de contenido | Formulario, filtros, datos y acciones de su tarea. |

El shell pertenece a la composición global o a presentación de la feature Issel. Las vistas de negocio componen su contenido y reutilizan el shell. En una app que ya tenga uno, integra el módulo sin reconstruir toda la raíz.

<a id="defaults"></a>

### Valores predeterminados

| Propiedad de `IsselDesktopConfig` | Valor inicial |
| --- | --- |
| `sidebarWidth` | 190 px lógicos. |
| `captionHeight` | 32 px lógicos, con un mínimo de 28. |
| `sidebarBreakpoint` | 900 px lógicos. Debe superar el ancho del sidebar. |
| `animationDuration` | 180 ms. |

`IsselDesktopScaffold` recibe el menú como `sidebar` y la app controla su apertura con `sidebarOpen`. Con un ancho igual o mayor al breakpoint, el sidebar ocupa espacio junto al contenido y anima su ancho con `Curves.easeOutCubic`. Si pasas `onSidebarClose`, aparece un botón de cierre en el borde del panel.

Por debajo del breakpoint, el mismo sidebar se superpone al contenido bajo la caption. Con `onSidebarClose`, tocar la barrera modal llama a ese callback. Actualiza `sidebarOpen` en el callback para cerrar el panel. El breakpoint se calcula con el ancho disponible en el shell.

### Shell reutilizable completo

Este ejemplo cambia secciones mediante `IndexedStack`. Con ancho amplio usa `IsselDesktopScaffold` y mantiene el sidebar abierto al elegir un destino. En ancho estrecho usa `Scaffold` y el `Drawer` de Flutter de 260 px lógicos, que cierra al seleccionar. Ambas composiciones reutilizan [`IsselNavigationPane`](../referencia/widgets/issel-navigation-pane.md).

<!-- dart-file: lib/commons/widgets/documentation_shell.dart -->
```dart
import 'package:flutter/material.dart';
import 'package:issel_code_widgets/issel_code_widgets.dart';

class DocumentationShell extends StatefulWidget {
  const DocumentationShell({
    super.key,
    required this.app,
    required this.overview,
    required this.components,
  });

  final IsselAppController app;
  final Widget overview;
  final Widget components;

  @override
  State<DocumentationShell> createState() => _DocumentationShellState();
}

class _DocumentationShellState extends State<DocumentationShell> {
  static const _items = [
    IsselNavigationItem(
      id: 'overview',
      label: 'Introducción',
      icon: Icons.home_outlined,
    ),
    IsselNavigationItem(
      id: 'components',
      label: 'Componentes',
      icon: Icons.widgets_outlined,
    ),
    IsselNavigationItem(
      id: 'appearance',
      label: 'Apariencia',
      icon: Icons.palette_outlined,
    ),
  ];

  String _selectedId = 'overview';
  bool _sidebarOpen = true;

  int get _selectedIndex => _items.indexWhere((item) => item.id == _selectedId);
  String get _title => _items[_selectedIndex].label;

  @override
  Widget build(BuildContext context) {
    final config = widget.app.config.desktop;
    final content = IndexedStack(
      index: _selectedIndex,
      children: [
        widget.overview,
        widget.components,
        SingleChildScrollView(
          padding: const EdgeInsets.all(24),
          child: IsselThemeSelector(controller: widget.app.theme),
        ),
      ],
    );

    return LayoutBuilder(builder: (context, constraints) {
      if (constraints.maxWidth < config.sidebarBreakpoint) {
        return Scaffold(
          appBar: AppBar(title: Text(_title)),
          drawer: Drawer(
            width: 260,
            child: SafeArea(
              child: Builder(
                  builder: (drawerContext) => _pane(
                        width: 260,
                        afterSelection: () =>
                            Scaffold.of(drawerContext).closeDrawer(),
                      )),
            ),
          ),
          body: content,
        );
      }

      return IsselDesktopScaffold(
        config: config,
        sidebarOpen: _sidebarOpen,
        onSidebarClose: () => setState(() => _sidebarOpen = false),
        sidebar: _pane(width: config.sidebarWidth),
        caption: IsselDesktopCaption(
          height: config.captionHeight,
          leading: _sidebarOpen
              ? null
              : IsselCaptionButton(
                  icon: const Icon(Icons.menu),
                  tooltip: 'Abrir menú',
                  onPressed: () => setState(() => _sidebarOpen = true),
                ),
          title: IsselBreadcrumbs(items: [
            IsselBreadcrumbItem(label: widget.app.config.title),
            IsselBreadcrumbItem(label: _title),
          ]),
        ),
        child: content,
      );
    });
  }

  Widget _pane({required double width, VoidCallback? afterSelection}) =>
      IsselNavigationPane(
        width: width,
        header: Text(widget.app.config.title),
        items: _items,
        selectedId: _selectedId,
        onSelected: (id) {
          setState(() => _selectedId = id);
          afterSelection?.call();
        },
      );
}
```

Muestra `DocumentationShell(app: app, overview: overviewWidget, components: galleryWidget)` en la raíz. `IndexedStack` mantiene las secciones montadas al cambiar la selección dentro de una misma composición. Si sus datos deben sobrevivir al cambio entre `Scaffold` e `IsselDesktopScaffold`, guarda ese estado por encima del `LayoutBuilder`.

## Mantener la barra al navegar

Monta un único `IsselDesktopScaffold` alrededor del navegador desde `MaterialApp.builder`. La barra y el estado del menú permanecen montados al cambiar de ruta. Conserva el mismo shell en ventanas estrechas para usar el sidebar superpuesto del paquete. La app controla la apertura y pasa `sidebarOpen` al scaffold.

| Acción | Estado del menú y de la ruta |
| --- | --- |
| Elegir otra sección | Conserva `sidebarOpen`. Si hay una sección raíz, consérvala con un predicado de `pushAndRemoveUntil` y vuelve a ella al elegirla en el menú. |
| Elegir la sección activa | Conserva el panel y la ruta actual sin insertar otra entrada en la pila. |
| Abrir un detalle o un paso | Añade la ruta sobre su sección y muestra Volver como control de navegación de la caption. Conserva el id de la sección para resaltar el destino correspondiente. |
| Volver del detalle | Usa `goBack()` para respetar `PopScope`. Al regresar, restablece el breadcrumb y el control de menú de la sección según el estado del panel. |
| Abrir un diálogo | Conserva el destino visible. Suspende las acciones de la app y de navegación mientras el diálogo esté activo y mantén disponibles los controles de ventana. |

Si existen varias secciones, incluye Configuración como un destino del menú. Cuando la app usa una barra sin menú de secciones, el engrane puede abrir Configuración como ruta secundaria con regreso a la vista de origen. Conecta `IsselThemeSelector` al tema de la app y guarda las preferencias de inicio maximizado o confirmación al cerrar si las ofrece el producto.

Entrega a `IsselNavigationPane` un `selectedId` derivado de la ruta y nombres estables en `RouteSettings`. Marca por separado sección y detalle para elegir el control de navegación de la barra. La app puede observar la página que queda arriba al abrir o cerrar una ruta. Consulta la [guía de navegación](06-navegacion.md).

### Transiciones de ruta

Aplica una transición de escala y fundido a las rutas Material de Windows en ambos temas. Crea el controlador y el observador una vez en la raíz de la app. Usa `buildShell` para colocar el navegador recibido en `IsselDesktopScaffold.child`.

<!-- dart-file: lib/doc_samples/windows_navigation_app.dart -->
```dart
import 'package:flutter/material.dart';
import 'package:issel_code_widgets/issel_code_widgets.dart';

ThemeData withWindowsRouteTransitions(ThemeData theme) => theme.copyWith(
      pageTransitionsTheme: PageTransitionsTheme(
        builders: {
          ...theme.pageTransitionsTheme.builders,
          TargetPlatform.windows: const ZoomPageTransitionsBuilder(),
        },
      ),
    );

Widget windowsNavigationApp({
  required IsselAppController app,
  required NavigatorObserver routeObserver,
  required Widget home,
  required Widget Function(BuildContext, Widget navigator) buildShell,
}) =>
    AnimatedBuilder(
      animation: app,
      builder: (context, child) => MaterialApp(
        navigatorKey: app.navigation.navigatorKey,
        navigatorObservers: [routeObserver],
        theme: withWindowsRouteTransitions(app.theme.lightTheme),
        darkTheme: withWindowsRouteTransitions(app.theme.darkTheme),
        themeMode: app.theme.themeMode,
        home: home,
        builder: (context, navigator) => buildShell(context, navigator!),
      ),
    );
```

La transición se aplica al contenido al entrar y al volver. Para un fundido sin escala, configura un `PageTransitionsBuilder` de Windows en ambos temas. Respeta la preferencia de reducir movimiento en la transición de contenido y en la duración de la animación del sidebar.

## Altura de caption y contenido completo

`IsselDesktopScaffold` reserva la altura de caption una vez en el modo normal. No sumes esa medida en cada vista. `caption.height` y `config.captionHeight` deben corresponder para evitar cortes.

`edgeToEdge: true` coloca el contenido en toda la ventana y superpone la barra. En ese modo el código actual omite el sidebar y su barrera. Protege los controles interactivos del contenido del área que cubre la caption. Puede servir para login/splash; la app decide qué secciones requieren sesión.

## Breadcrumbs y acciones

`IsselBreadcrumbItem` admite etiqueta, `onTap`, `onCopy` y tooltip de copia. La copia es un callback de la app, no una operación automática del breadcrumb. Limita el ancho y deja que las etiquetas hagan ellipsis. En escritorio, un botón Volver debe respetar la pila real, y abrir el menú debe conservar su acción independiente.

`IsselCaptionButton` mide 28 × 28 por defecto, con icono de 20, radio 6, tooltip y comportamiento de teclado/foco de `IconButton`. Aumenta su tamaño en una interfaz táctil; puedes usar 44 en móvil. Los destinos deshabilitados se indican con `IsselNavigationItem.enabled: false`.

## Ventanas nativas

El paquete ofrece dos puntos de integración:

```dart
// Fragmento de composición; el adaptador lo proporciona la app:
IsselDesktopCaption(
  title: const Text('Inventario'),
  dragAreaBuilder: (context, child) => windowAdapter.dragArea(child),
  windowControls: windowAdapter.controls,
)
```

`windowAdapter` pertenece a la app y conecta las operaciones nativas a los espacios de la caption. En Windows, inicializa `window_manager` antes de mostrar la ventana. Toma 1280 × 720 px lógicos como referencia de tamaño inicial y fija un mínimo que mantenga usable la vista más exigente. Si usas una caption propia, oculta la barra nativa al configurar los controles de minimizar, maximizar, restaurar y cerrar.

Si integras `snap_layouts`, actualiza la región del botón de maximizar después del layout y cuando cambien la geometría o la escala de pantalla. Convierte el rectángulo a píxeles físicos con `MediaQuery.devicePixelRatioOf(context)`.

La caption deja acciones y controles fuera del área arrastrable; el título queda dentro cuando usas `dragAreaBuilder`. Si el título contiene breadcrumbs interactivos, comprueba que arrastre y pulsación no compitan. Conserva listeners del estado de maximización, inicialización fuera de `build` y liberación al cerrar. Una ejecución web verifica composición, pero no prueba estos controles nativos.

## Casos que conviene comprobar

- Selecciona una sección distinta y luego la misma con el drawer anclado y superpuesto. Comprueba que siga abierto y que no se duplique la ruta.
- Abre un detalle, confirma que la caption ofrece Volver y regresa a la sección. Revisa la selección, los breadcrumbs, el control de menú y la transición en los dos temas.
- Prueba el `Drawer` móvil, los destinos deshabilitados y el modo `edgeToEdge`. En Windows nativo, prueba también los tamaños de ventana, el arrastre y los controles nativos.
