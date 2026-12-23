# 🔐 Generador de contraseñas de Firefox

Generador de contraseñas aleatorias que usa exactamente el mismo algoritmo que Firefox (`PasswordGenerator.sys.mjs`). Un solo archivo `index.html`, sin dependencias.

## 🔗 Demo

👉 **[https://albertescanes.github.io/password-generator/](https://albertescanes.github.io/password-generator/)**

## ✨ Características

- Mismo algoritmo que Firefox (copia literal, solo sin el `export`).
- Aleatoriedad criptográfica con `crypto.getRandomValues` y rechazo para evitar sesgo.
- Sin caracteres ambiguos (`l`, `o`, `I`, `O`, `1`, `0`).
- Barajado Fisher-Yates tras sembrar los caracteres obligatorios.
- Configurable: longitud (4–255) y tipo de caracteres. Por defecto: 15 y todas las clases activas, igual que Firefox.

## 📄 Licencia

El algoritmo `PasswordGenerator` proviene de Firefox y está bajo **MPL-2.0**. El resto del archivo usa la misma licencia. Ver [`LICENSE`](./LICENSE).

## 🙏 Créditos

Algoritmo original: [Mozilla Firefox](https://github.com/mozilla-firefox/firefox/blob/d8abd37c3849693cbac603a2256bf3cd2bcc5ff6/toolkit/components/passwordmgr/shared/PasswordGenerator.sys.mjs), port de Chromium (Copyright 2018 The Chromium Authors).
