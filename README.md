# Gboard You — Android keyboard starter (v0.1)

This is a native Kotlin Android Studio project for an offline custom keyboard.

## Included in this starter
- Android Input Method Service registration
- Gboard-inspired QWERTY layout
- Basic key input, backspace, enter, shift, and IME switch button
- Appearance settings for background, key, special-key, and text colors
- Keyboard height setting
- No INTERNET permission and no typed-text logging/storage

## Build
1. Open this folder in Android Studio.
2. Let Gradle sync (Android Gradle Plugin 8.7.3, Kotlin 2.0.21).
3. Build > Build Bundle(s) / APK(s) > Build APK(s).
4. Install the APK, open Gboard You, then tap "Выбрать клавиатуру Gboard You".
5. Select Gboard You in Android's input method picker.

## Important
This is an early starter, not a finished Gboard replacement. Language switching, prediction,
emoji panel, clipboard history, swipe typing, per-key editor, theme export/import, and numeric
layouts are planned for later versions. The current layout is a basic prototype.
