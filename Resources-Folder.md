# `Resources/` Folder

The `Resources/` directory provides a centralized place for managing application assets such as localized strings, icons, and layout views — inspired by Android-style resource management.

---

## Folder Structure

```
Resources/
├── Icons/
│   └── avalonia-logo.ico
├── Values/
│   └── strings.xml
└── Views/
    └── main_view.axaml
```

---

## `Resources/Values/`

This folder contains localized and shared string resources in an Android-style XML format.

### `strings.xml`

A structured XML file used to define string resources for the UI.

```xml
<resources>
  <string name="window_title">Avalonia Template</string>
  <string name="welcome_message">Welcome to the app!</string>
</resources>
```

---

## How It Works

All resources from the `.xml` files are loaded on application startup using the `ResourceLoader` utility class. This builds an internal dictionary for key-based lookup of strings.

---

### Resource Lookup in XAML

We use a custom `MarkupExtension` to retrieve strings from the `.xml` files in a declarative way.

#### Syntax

```xml
<TextBlock Text="{res:Resources strings/window_title}" />
```

- `strings/window_title` is resolved to `"Avalonia Template"`
- Gracefully falls back to `[missing:window_title]` if not found

---

### Supported Features

- Android-style syntax
- Localizable strings
- Compile-time-safe XAML integration via `MarkupExtension`
- Auto-loaded at app startup

---

## `Resources/Icons/`

A standard location for storing app icons.

---

## `Resources/Views/`

Used for storing shared layout files or view fragments in `.axaml` format.

Example use:
```xml
<UserControl>
  <!-- Shared view fragment -->
</UserControl>
```

---

## Best Practices

- Name resources using snake_case or lowerCamelCase
- Use consistent prefixes for logical grouping (e.g., `msg_`, `lbl_`, `title_`)
- Avoid hardcoded strings in views
- Use `@strings/...` in XAML for consistency
