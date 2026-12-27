# Instalación y compatibilidad

Puedes agregar Issel Code Widgets a un proyecto Flutter existente y empezar con un solo componente. Si quieres probarlo en un proyecto aparte, utiliza la [app de ejemplo](../ejemplos/01-primera-app.md).

## Preparar el entorno

Necesitas Flutter y una copia del paquete. Si lo obtienes desde el repositorio GitHub oficial, también necesitas Git y acceso a ese repositorio. Antes de comenzar, comprueba tu instalación:

```bash
flutter --version
flutter doctor
git --version
```

Usa un SDK moderno y valida tu combinación de Flutter, Dart y el paquete. El código utiliza APIs como `ColorScheme.surfaceContainer`, `CardThemeData`, `Row.spacing`, `Column.spacing` y `Color.withValues`. Esta documentación no establece un mínimo efectivo que no se haya probado.

## Agregar el paquete a una app

Abre el `pubspec.yaml` de tu app y agrega `issel_code_widgets` dentro del bloque `dependencies`.

```yaml
dependencies:
  flutter:
    sdk: flutter
  issel_code_widgets:
    git: https://github.com/IsselCode/issel_code_widgets.git
```

Si estás desarrollando el paquete y tienes ambos proyectos en carpetas hermanas, puedes usar una dependencia local en tu app de prueba.

```yaml
dependencies:
  flutter:
    sdk: flutter
  issel_code_widgets:
    path: ../issel_code_widgets
```

La ruta local se resuelve desde el `pubspec.yaml` de tu app y apunta a la carpeta que contiene el `pubspec.yaml` y el directorio `lib/` del paquete. La dependencia Git utiliza la rama predeterminada del repositorio. [Dependencias Git en Dart](https://dart.dev/tools/pub/dependencies#git-packages)

Resuelve las dependencias:

```bash
flutter pub get
flutter pub deps
```

Comprueba que `issel_code_widgets` aparece en las dependencias resueltas. Para Git, revisa la URL de `pubspec.lock`; para una dependencia local, revisa la ruta resuelta. Si tu aplicación ya tiene el paquete y quieres obtener los cambios más recientes del repositorio, ejecuta `flutter pub upgrade issel_code_widgets`; consulta la [guía oficial de actualización de dependencias](https://dart.dev/tools/pub/cmd/pub-upgrade). La carpeta `example/` del paquete tiene una configuración interna de desarrollo distinta; no copies su dependencia sin comprobar que se ajusta a tu app.

## Elegir el import

| Import | Uso |
| --- | --- |
| `package:issel_code_widgets/issel_code_widgets.dart` | Widgets, tema, app, navegación y escritorio desde presentación/composición. |
| `package:issel_code_widgets/issel_app.dart` | Configuración, controladores de app/presentación y tema. |
| `package:issel_code_widgets/issel_navigation.dart` | Sólo servicio de navegación. |
| `package:issel_code_widgets/issel_desktop.dart` | Piezas y configuración de escritorio. |
| `package:issel_code_widgets/issel_core.dart` | Excepciones, fallos y resultados de datos/dominio. |

Los tipos core se exportan únicamente desde `issel_core.dart`. La biblioteca core utiliza Dart sin imports Flutter; la dependencia que la contiene sigue siendo un paquete Flutter. No importes `lib/src/...` desde una app consumidora.

Para construir UI necesitas también Flutter; el barrel Issel no reexporta `material.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:issel_code_widgets/issel_code_widgets.dart';
```

## Preparar la skill

Si vas a integrar el paquete con un agente, puedes preparar la skill en su entorno. [Descarga e instalación de la skill](03-uso-de-la-skill.md#descargar-la-skill)

## Primera verificación

Abre la pantalla que modificaste y comprueba que el componente se muestra y responde a su acción. Si compartes el tema, prueba Claro y Oscuro. Si agregaste navegación, abre un detalle y verifica que puedes volver al destino esperado.

Puedes recorrer estos pasos en la [app de ejemplo](../ejemplos/01-primera-app.md).

El paquete utiliza `auto_size_text`, `file_picker` y `shimmer`. Sus widgets de imágenes locales requieren assets declarados por la app; las fuentes y los plugins nativos de ventana también pertenecen a la app. Consulta las [recetas de integración](../../../../../Desktop/issel_code_widgets/docs/ejemplos/04-recetas.md).

Revisa los [créditos y licencias](../referencia/creditos.md) para conocer la autoría, el uso y las licencias de esas dependencias.
