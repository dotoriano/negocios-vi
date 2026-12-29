# Negocios VI — Dotoriano Edition (0.1.0-beta)

Una ampliación **no oficial** de [Vice Life 0.5.0](https://github.com/lolelgta/vice-life) para GTA VI, exclusivamente para el modo historia sin conexión. No incluye el juego, runners, claves, partidas, cachés ni otros mods.

![Vista de demostración del panel Sunset](preview.png)

> La imagen es una vista previa del panel con datos de demostración, no una captura de gameplay.

## Qué añade
- Menú Negocios en español: finanzas, empleados, almacén, gerencia y mercado.
- 35 negocios disponibles entre los originales y nuevas ubicaciones; 38 propiedades habilitadas. La gestión avanzada se ofrece únicamente en **Alpha Convenience Store (Port Gellhorn, $85.000)** en esta beta.
- En Alpha: cajero, reponedor, gerente y vigilante; habilidades y salarios; contratación/despido; pedidos automáticos del gerente, existencias por producto, reposición desde almacén, ventas, pérdidas y márgenes; reserva para gastos y caja fuerte con recaudación presencial; informes y avisos. Vigilante visible, patrulla experimental.
- Sin marcadores automáticos de propiedades; GPS bajo demanda. Acceso de personal para propietario en locales ampliados experimental.
- No se modifica la partida durante la instalación. El estado propio del mod se almacena en los datos de Vice Life durante el juego.

## Requisitos
- GTA VI (modo historia solamente) build 1.0.2.1, instalación propia legítima.
- [VISE 1.2.0](https://github.com/letilav0/VISE/releases/tag/v1.2.0).
- [Vice Life 0.5.0](https://github.com/lolelgta/vice-life/releases/tag/v0.5.0) instalado primero, sin otras modificaciones a sus módulos.
- Probado parcialmente en Suspect Classic 3.0.0. Otros runners (incluido Native) no están verificados. No se distribuye ningún runner.
- No combinar con Rent Mod ni otros mods de compra de propiedades que puedan duplicar interacciones. Haz una copia de partidas antes de instalar.

## Descarga

**[Descargar Negocios VI 0.1.0-beta](Negocios-VI-0.1.0-beta-publico.zip)**. El ZIP incluye el parche, código fuente Luau y C++, licencias, instalador y pruebas. Descomprime primero el paquete.

## Instalación segura (Windows)
1. Cierra completamente el juego y el launcher.
2. Descarga y configura las dependencias desde sus autores.
3. En PowerShell, desde la raíz de este paquete, ejecuta ` .\Install.ps1 -RunnerRoot "RUTA_A_TU_RUNNER" -WhatIf ` para revisar los archivos.
4. Si el diagnóstico es correcto, repite sin `-WhatIf`. El instalador comprueba hashes de los ficheros, no sobrescribe una versión diferente y crea copia de los originales. No modifica `scripts/.data` ni partidas.
5. Arranca el juego. Pulsa **N** o mantén **R3 + cuadrado** unos 0,6 s; cruceta para navegar, X para confirmar y círculo para volver. El atajo está desactivado mientras se mantienen L1/R1.

Para retirar el parche, cierra el juego, restaura los archivos listados en el respaldo y retira solamente los archivos nuevos anotados en el manifiesto del respaldo. Conserva tus datos y partidas. No borres la carpeta scripts.

## Código y pruebas
El overlay en `patch/` contiene módulos Luau modificados/nuevos. El renderer C++ y sus cabeceras públicas están en `src/`. Para recompilar en Windows, ejecuta `Build.ps1` desde Developer PowerShell de Visual Studio 2022 (MSVC x64; Windows SDK). Los scripts de pruebas Luau se ejecutan sin el juego mediante `Test.ps1 -LuauExe ruta\luau.exe`. No ejecutan compras reales.

**Estado:** beta de desarrollo. Parte del sistema de Alpha y la aparición del vigilante se comprobaron en una partida real de Classic. El diseño Sunset 1.4 y esta edición reducida del catálogo necesitan prueba visual en juego. Las pruebas sin juego no demuestran compatibilidad universal. La gestión de los demás negocios es básica. No hay negocio de drogas ni otros mods experimentales incluidos.

## Licencia y créditos
Negocios VI es una modificación de Vice Life, de lolelgta, distribuida bajo GPL-3.0-or-later (ver LICENSE). Mantiene sus avisos y THIRD-PARTY.md. Código adicional identificado en el manifiesto y en los cambios de Dotoriano (2026-12-28/29). El runtime VISE y la cabecera de nlohmann/json conservan sus licencias MIT en licenses/. Catalogación: 17 ubicaciones de tiendas del módulo original de Vice Life y un local de prueba inspeccionado en el juego. No contiene el catálogo de Rent Mod sin licencia de redistribución, ni su código. No afiliado a Rockstar Games ni Take-Two.

## English summary
This is an unofficial Spanish-language expansion for Vice Life 0.5.0 (GPL-3.0-or-later) for offline story mode. Features: management dashboard, simulated stock, employee roles and skills, manager policies, sales, costs, safe collection and tracked security guard. Advanced management is currently limited to the Alpha convenience store pilot. 35 businesses, 38 enabled properties. Requires VISE 1.2.0 and Vice Life 0.5.0. See the status caveats above; no game files are distributed.
