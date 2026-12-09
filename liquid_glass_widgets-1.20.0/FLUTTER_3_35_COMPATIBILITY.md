# Local Flutter 3.35.7 compatibility changes

Used by transientmobile through a path dependency.

- Removed the newer FragmentShader.setImageSampler filterQuality argument;
  Flutter 3.35 uses its default sampling behavior.
- Removed OverlayPortal.overlayLocation: nearestOverlay; the older constructor
  uses the nearest overlay by default.
- Replaced TickerMode.valuesOf(context).enabled with TickerMode.of(context).
- Imported Material PageTransitionsBuilder explicitly in glass_page.dart.

macOS debug build verified. Standard rendering is covered by the consuming
application widget test. Premium effects and Harmony device rendering require
manual visual validation. These changes are local and must be preserved when
replacing this package directory.

- iOS: resolve the visible FlutterViewController through the active key window,
  because Flutter 3.35 FlutterPluginRegistrar has no viewController property.
  If no active Flutter view exists, reserved-region observation returns empty.
