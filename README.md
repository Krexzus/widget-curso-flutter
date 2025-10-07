# Flutter Home Screen Widgets

Una aplicación Flutter que demuestra cómo crear y gestionar widgets de pantalla de inicio en Android, incluyendo la integración con gráficos Flutter y datos dinámicos.

## Características

- **Widgets de Android**: Widgets nativos de Android que muestran contenido de la app Flutter
- **Integración Flutter-Android**: Comunicación bidireccional entre Flutter y código nativo Android
- **Gráficos Dinámicos**: Captura de widgets Flutter como imágenes para mostrar en widgets Android
- **Gestión de Datos**: Almacenamiento y recuperación de datos usando SharedPreferences
- **Interfaz Moderna**: UI limpia con Material Design

## Funcionalidades Implementadas

### 1. Widget de Android
- Widget personalizado `NewsWidget` que muestra:
  - Título de artículo
  - Descripción del artículo
  - Imagen de gráfico generada desde Flutter
- Actualización automática del contenido
- Manejo seguro de datos nulos

### 2. Integración Flutter
- Captura de widgets Flutter como imágenes
- Método `renderFlutterWidget` para generar imágenes de gráficos
- Comunicación con widgets Android usando `home_widget`
- Gestión de archivos de imagen

### 3. Pantallas de la App
- **Home Screen**: Lista de artículos con gráficos interactivos
- **Article Screen**: Vista detallada de artículos individuales
- Navegación fluida entre pantallas
- Datos de ejemplo realistas

### 4. Correcciones de Bugs
- ✅ Solucionado: NullPointerException en NewsWidget
- ✅ Verificación de null para nombres de archivo
- ✅ Manejo seguro de SharedPreferences
- ✅ Compatibilidad con home_widget 0.8.0

## Estructura del Proyecto

```
lib/
├── main.dart              # Punto de entrada de la app
├── home_screen.dart       # Pantalla principal con lista de artículos
└── article_screen.dart    # Pantalla de detalle de artículo

android/
├── app/src/main/java/com/mydomain/homescreen_widgets/
│   └── NewsWidget.kt      # Widget nativo de Android
└── app/src/main/res/
    ├── layout/
    │   └── news_widget.xml # Layout del widget
    └── xml/
        └── news_widget_info.xml # Configuración del widget
```

## Tecnologías Utilizadas

- **Flutter**: Framework principal
- **Kotlin**: Para el widget nativo de Android
- **home_widget**: Plugin para comunicación Flutter-Android
- **fl_chart**: Para gráficos interactivos
- **SharedPreferences**: Almacenamiento de datos
- **Material Design**: Sistema de diseño

## Instalación y Configuración

1. **Clona el repositorio:**
```bash
git clone [URL_DEL_REPOSITORIO]
cd homescreen_codelab
```

2. **Instala las dependencias:**
```bash
flutter pub get
```

3. **Ejecuta en Android:**
```bash
flutter run
```

4. **Agregar Widget a la Pantalla de Inicio:**
   - Mantén presionado en la pantalla de inicio de Android
   - Selecciona "Widgets"
   - Busca "homescreen_widgets"
   - Arrastra el widget "News Widget" a tu pantalla de inicio

## Uso

### En la App Flutter:
1. Abre la aplicación
2. Navega por los artículos en la pantalla principal
3. Toca un artículo para ver los detalles
4. Los datos se actualizan automáticamente en el widget

### Widget de Android:
- Muestra el título y descripción del último artículo visto
- Incluye un gráfico generado desde Flutter
- Se actualiza cuando interactúas con la app

## Problemas Resueltos

### NullPointerException en NewsWidget
**Problema**: La app se cerraba al intentar crear un File con filename null.

**Solución**: Agregada verificación de null antes de crear el objeto File:
```kotlin
val imageName = widgetData.getString("filename", null)
if (imageName != null) {
    val imageFile = File(imageName)
    // ... resto del código
} else {
    println("No filename provided for widget image")
}
```

### Compatibilidad con home_widget 0.8.0
**Problema**: Método `renderFlutterWidget` requería parámetros Size opcionales.

**Solución**: Agregados parámetros Size con valores por defecto:
```dart
await HomeWidget.renderFlutterWidget(
  chart,
  key: 'chart',
  logicalSize: const Size(400, 400),
  pixelRatio: 3.0,
);
```

## Capturas de Pantalla

La aplicación incluye:
- Lista de artículos con gráficos de líneas
- Vista detallada de artículos
- Widget de Android funcional en la pantalla de inicio
- Integración perfecta entre Flutter y Android nativo

## Contribuciones

Este proyecto demuestra las mejores prácticas para:
- Integración Flutter-Android
- Creación de widgets nativos
- Manejo de datos entre plataformas
- Captura de widgets Flutter como imágenes

## Licencia

Este proyecto está bajo la licencia MIT. Ver el archivo LICENSE para más detalles.

## Notas Técnicas

- Requiere Android API nivel 24 o superior
- Optimizado para dispositivos Android
- Incluye manejo de errores robusto
- Código documentado y comentado