# Negocios VI 0.1.2 beta – edición teléfono

Ampliación de Vice Life 0.5.0 para el modo historia sin conexión de GTA VI. App de negocios en el propio teléfono; caja, catálogo, equipo, almacén, gerencia e historial.

[Descargar Negocios VI 0.1.2 beta](https://raw.githubusercontent.com/dotoriano/negocios-vi/main/Negocios-VI-0.1.2-beta-publico.zip) · [Pruebas](QA-0.1.2.md) · [Versión anterior](Negocios-VI-0.1.0-beta-publico.zip)

![Vista previa con datos ficticios](preview-mobile.png)

**35 negocios, 38 propiedades habilitadas.** Gestión avanzada en Alpha Convenience Store (Port Gellhorn, $85.000); los demás negocios tienen gestión básica. No contiene el catálogo privado sin licencia de redistribución, ni partidas, datos personales o archivos del juego.

## Cambios
- App nativa con Phone-kit: consulta de cartera y detalle, navegación con mando, validación de respuestas y recuperación de desconexiones.
- Pagos pendientes identificados y protección persistente frente a cobros duplicados tras un fallo de guardado.
- Empleados, habilidades, pedidos automáticos, stock de productos, ventas, gastos, márgenes y recaudación presencial en Alpha.
- Auditoría aislada de 3.000 escenarios, pruebas de almacenamiento de 20 días y comprobaciones del SDK. Esta beta todavía requiere una prueba completa en juego.

## Requisitos
- Instalación legítima propia del juego, build 1.0.2.1, modo historia.
- [VISE 1.2.1](https://github.com/letilav0/VISE) y [Phone-kit 0.3.0](https://github.com/dazacode/phone-kit), instalados y activos.
- [Vice Life 0.5.0](https://github.com/lolelgta/vice-life) como base. Probado aisladamente con Suspect Classic 3.1.0; Native y otros motores no verificados.

## Instalación segura (Windows)
1. Cierra completamente el juego y launcher. Haz copia de tus partidas y datos del mod.
2. Instala las dependencias desde sus autores.
3. Esta versión usa el efectivo nativo de VISE. Guarda fuera de plugins una copia de vicelife_wallet.asi si el paquete original de Vice Life lo instaló. Si actualizas desde Negocios VI 0.1.0, archiva también plugins/negocios_panel.asi (antiguo overlay) fuera de la carpeta de plugins. No elimines las partidas ni scripts/.data.
4. Descomprime el ZIP. Ejecuta Install.ps1 -RunnerRoot "RUTA_A_TU_RUNNER" -WhatIf. Revisa las rutas; después ejecuta sin -WhatIf. El instalador comprueba hashes, conserva una copia de los ficheros y rechaza versiones no reconocidas.
5. Carga tu partida, abre el teléfono y selecciona Negocios. Para comprar Alpha visita el local; la app no compra remotamente. Prueba las opciones con tu propio efectivo del juego.

Para retirar el parche, con el juego cerrado restaura solamente los archivos del respaldo de instalación. No borres scripts/.data ni partidas. Mantén separados Rent Mod y otros sistemas de propiedades que se solapen.

## Licencia y créditos
GPL-3.0-or-later, derivado de Vice Life. Consulte LICENSE, NOTICE.md y THIRD-PARTY.md. Se entrega todo el código modificado; no se suministra el juego, runners ni plugins de terceros. No afiliado a Rockstar Games ni Take-Two.

## English summary
Public phone-app beta for Vice Life, with 35 businesses and advanced management at Alpha only. Requires VISE 1.2.1, Phone-kit 0.3.0 and Vice Life 0.5.0. Back up saves, close game, disable the legacy wallet/panel plugins, dry-run installer, and install only on a compatible clean runner or the previous public beta. No private catalog, personal data or game files included. Full gameplay verification pending.
