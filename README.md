  # Don Quijote: salvapantallas para Linux

  Molinos al atardecer, don Quijote y Sancho cabalgando, y citas del libro.
  Para XScreenSaver en X11. Probado en XFCE.

  ## Dependencias

  - Arch: `xscreensaver python-gobject python-cairo gtk3`
  - Debian/Ubuntu: `xscreensaver python3-gi python3-gi-cairo gir1.2-gtk-3.0`

  ## Instalación

  1. `sudo install -m 755 quijote /usr/local/bin/quijote`
  2. Añade esta línea debajo de `programs:` en `~/.xscreensaver`:

         "Don Quijote"  /usr/local/bin/quijote  \n\

  3. Selecciónalo en `xscreensaver-settings`.

  Para verlo en una ventana, ejecuta `quijote`.
