---
title: Flutter
description: Flutter getting-started notes, from environment setup to Widget basics, with analogies to Vue / Compose knowledge.
overview: true
---

# Flutter

Google's cross-platform UI framework: one Dart codebase compiles to Android / iOS / Web / desktop apps. The framework draws the UI itself (Skia / Impeller) instead of using a WebView, so the look and feel is consistent across platforms.

## In one sentence

Flutter = **Dart language** + **declarative Widget UI** + **built-in rendering engine**

## Analogies to stacks you already know

| What you know         | Flutter counterpart                                              |
| --------------------- | ---------------------------------------------------------------- |
| Vue components        | Widgets (everything is a Widget, including styles)               |
| Reactive data-driven updates | Declarative UI; `setState` triggers a rebuild             |
| CSS flexbox           | `Column` / `Row` / `Stack` layout Widgets                        |
| Element Plus components | Material 3 / Cupertino built-in component libraries            |
| H5 hot update         | Hot Reload, effective in seconds                                 |

## Notes

| Page                         | Content                                                          |
| ---------------------------- | ---------------------------------------------------------------- |
| [Setup](./setup.md)          | SDK installation, China mirrors, `flutter doctor`, running it    |
| [Widget Basics](./widget.md) | The two kinds of Widgets, layout, common components              |

## TODO

- State management (`setState` → Provider / Riverpod)
- Routing and navigation
- Networking (http / dio)
- Deep dive comparing Flutter with Vue / Compose mental models
