<div align="center">

# OTA repair with DirtyFrag

**Referencia: restauración de OTA/FOTA tras la inyección del kernel mediante DirtyFrag (y sus versiones derivadas, o forks)**

[🇷🇺 Русский](README.md) · [🇬🇧 English](README.en.md) · [🇪🇸 Español](README.es.md)

</div>

---

> [!WARNING]
> **El parcheador puede dejar de funcionar si instalas las actualizaciones.**
> Una actualización OTA puede incrementar la versión del bootloader (en el dispositivo probado, U5 → S6). No todas las OTA elevan la revisión del bootloader. Si todavía necesitas el parcheador, comprueba primero la compatibilidad y solo después actualiza.

---

## Qué es esto

Una guía de referencia para el caso en que las actualizaciones OTA dejaron de funcionar tras la inyección del kernel mediante **DirtyFrag** (o sus versiones derivadas, o forks). Aquí se explica cómo restaurar los paquetes OTA/FOTA **directamente desde el sistema en ejecución**, sin necesidad de flashear, y qué hacer si eso no funciona.

---

## Tarjetas de navegación

| | Paso | Qué hace |
|:--:|---|---|
| ⚡ | [Reactivación rápida mediante ADB](#1-reactivación-rápida-mediante-adb) | Activar todos los paquetes OTA/FOTA |
| 🧩 | [Error «paquete no encontrado»](#2-error-paquete-no-encontrado) | Restaurar el APK del sistema eliminado |
| ✅ | [Verificación de paquetes](#3-verificación-de-paquetes) | Asegurarse de que todo está en su sitio |
| 🔄 | [Reinicio](#4-reinicio) | Validación del sistema y de la actualización OTA |
| 🆘 | [Si no funcionó](#5-si-no-funcionó) | Smart Switch / Odin |

---

## 1. Reactivación rápida mediante ADB

Conecta el teléfono por ADB y activa todos los paquetes responsables de OTA/FOTA:

```bash
adb shell pm enable --user 0 com.sec.android.soagent
adb shell pm enable --user 0 com.wssyncmldm
adb shell pm enable --user 0 com.samsung.android.app.updatecenter
adb shell pm enable --user 0 com.sec.android.app.updater
adb shell pm enable --user 0 com.samsung.sdm
```

`com.samsung.sdm` es un paquete de reserva: actívalo por si acaso.

Esto activa todos los paquetes necesarios para OTA/FOTA. La lista procede del dispositivo probado: la presencia y los nombres de los paquetes pueden variar entre versiones de firmware One UI y regiones.

---

## 2. Error «paquete no encontrado»

Si aparece un registro de Java enorme, en el 60–70% de los casos el error indica que el paquete no se encuentra. Se soluciona así:

```bash
adb shell cmd package install-existing com.wssyncmldm
```

Por qué funciona: lo más probable es que el script simplemente **elimine la aplicación** para evitar las actualizaciones. Pero la aplicación debe restaurarse, ya que está en la partición del sistema.

Si no se instaló, flashea el kernel o el firmware original. O intenta buscar el paquete APK por separado, aunque es poco probable que lo consigas.

---

## 3. Verificación de paquetes

Después de instalar, comprueba que los paquetes están en su sitio.

Paquetes del sistema:

```bash
adb shell pm list packages -s | grep -iE "wssyncmldm|sdm|updater|soagent"
```

Paquetes habilitados:

```bash
adb shell pm list packages -e | grep -iE "wssyncmldm|soagent|updatecenter|sdm"
```

Si aparecen todos los paquetes que activamos o instalamos, la tasa de éxito estimada es de alrededor del **80%** (una estimación aproximada del autor en el dispositivo probado, no una medición estadística).

---

## 4. Reinicio

> [!CAUTION]
> **El siguiente paso es crítico.**

Una vez completada la verificación de los paquetes, reinicia el dispositivo.

> [!WARNING]
> Es posible que se produzca un bootloop una o dos veces, o un arranque lento en la pantalla de inicio **«Samsung Galaxy Knox»**, debido a la revalidación del sistema y a la comprobación de la actualización OTA. Este comportamiento se observó en el dispositivo probado; no está garantizado en otros dispositivos. Espera a que el dispositivo termine de arrancar.

Una vez que el dispositivo haya reiniciado correctamente, intenta instalar la actualización.

---

## 5. Si no funcionó

Si la actualización no se instala y muestra errores, las únicas salidas son:

- **Smart Switch**
- **Odin** + firmware original

---

## Probado

Probado en **Samsung Galaxy S26, One UI 9**: la actualización con el parche de seguridad de **noviembre de 2026**. La validación pasó y la actualización se descargó.

> [!IMPORTANT]
> En el dispositivo probado, la actualización incrementó la versión del bootloader (U5 → S6); por ello, el exploit puede dejar de funcionar.
