<div align="center">

# OTA repair with DirtyFrag

**Referencia: restauración de OTA/FOTA tras la inyección del kernel mediante DirtyFrag (y sus forks)**

[🇷🇺 Русский](README.md) · [🇬🇧 English](README.en.md) · [🇪🇸 Español](README.es.md)

</div>

---

> [!WARNING]
> **El parcheador puede dejar de funcionar si instalas las actualizaciones.**
> Una actualización OTA eleva el bootloader (por ejemplo, U5 → S6). Después de eso, el exploit DirtyFrag puede dejar de ejecutarse en la nueva versión. Si todavía necesitas el parcheador, comprueba primero la compatibilidad y solo después actualiza.

---

## Qué es esto

Una guía de referencia para el caso en que las actualizaciones OTA dejaron de funcionar tras la inyección del kernel mediante **DirtyFrag** (o sus forks). Aquí se explica cómo restaurar los paquetes OTA/FOTA **directamente desde el sistema en ejecución**, sin reflashear — y qué hacer si eso no funciona.

---

## Tarjetas de navegación

| | Paso | Qué hace |
|:--:|---|---|
| ⚡ | [Enable rápido vía ADB](#1-enable-rápido-vía-adb) | Activar todos los paquetes OTA/FOTA |
| 🧩 | [Error «paquete no encontrado»](#2-error-paquete-no-encontrado) | Restaurar el APK del sistema eliminado |
| ✅ | [Verificación de paquetes](#3-verificación-de-paquetes) | Asegurarse de que todo está en su sitio |
| 🔄 | [Reinicio](#4-reinicio) | Validación del sistema y de la OTA |
| 🆘 | [Si no funcionó](#5-si-no-funcionó) | Smart Switch / Odin |

---

## 1. Enable rápido vía ADB

Conecta el teléfono por ADB y activa todos los paquetes responsables de OTA/FOTA:

```bash
adb shell pm enable --user 0 com.sec.android.soagent
adb shell pm enable --user 0 com.wssyncmldm
adb shell pm enable --user 0 com.samsung.android.app.updatecenter
adb shell pm enable --user 0 com.sec.android.app.updater
adb shell pm enable --user 0 com.samsung.sdm
```

`com.samsung.sdm` es un paquete de reserva — actívalo por si acaso.

Esto activa todos los paquetes necesarios para OTA/FOTA.

---

## 2. Error «paquete no encontrado»

Si aparece un enorme **log de JAVA**, en el 60–70% de los casos contiene el error de que el paquete no se encuentra. Se soluciona así:

```bash
adb shell cmd package install-existing com.wssyncmldm
```

Por qué funciona: lo más probable es que el script simplemente **elimine la aplicación** para evitar las actualizaciones. Pero la aplicación debe volver a instalarse, ya que está en la partición del sistema.

Si no se instaló — flashea el kernel / firmware stock. O intenta buscar el paquete APK por separado, aunque es poco probable que lo consigas.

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

Si aparecen todos los paquetes que activamos/instalamos, el éxito es del **80%**.

---

## 4. Reinicio

> [!CAUTION]
> **El siguiente paso es importante y clave.**

Cuando los paquetes validen, reinicia el dispositivo.

> [!WARNING]
> Puede haber un bootloop una o dos veces, o un arranque largo en la pantalla de inicio **«Samsung Galaxy Knox»** — debido a la revalidación del sistema y a la comprobación OTA. Es de esperar; dale tiempo al dispositivo.

Si el reinicio se completó — intenta instalar la actualización.

---

## 5. Si no funcionó

Si la actualización no se instala y da errores — las únicas salidas son:

- **Smart Switch**
- **Odin** + firmware stock

---

## Probado

Probado en **Samsung Galaxy S26, One UI 9** — la actualización con el parche de seguridad de **noviembre de 2026**. La validación pasó y la actualización se descargó.

> [!IMPORTANT]
> **El exploit puede dejar de funcionar debido al aumento del bootloader — U5 → S6.**
