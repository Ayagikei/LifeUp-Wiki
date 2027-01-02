<h1 align="center" padding="100">Cliente de escritorio (API) en red local 🖥</h1>

Gestiona las tareas, las entradas del diario y los artículos de la tienda del teléfono desde Windows, Linux o macOS. El cliente se conecta a LifeUp Cloud por la red local.

**No es una app independiente.** Lee los datos offline de LifeUp desde tu teléfono mediante acceso por API.

## Vista previa de LifeUp Desktop 2.0 :id=desktop_preview

> [!NOTE]
> **La versión 2.0 sigue en desarrollo y aún no se ha publicado.** El temporizador de concentración funciona sin conexión en el ordenador. Para sincronizar y leer datos necesitas conectarte al teléfono vinculado. En versiones anteriores, haz cambios como quitar la condición de fin de una tarea recurrente desde el teléfono.

En **Ajustes → Idioma**, usa el idioma del sistema o elige entre 14 idiomas. Reinicia la aplicación para aplicar el cambio.

Desliza las imágenes hacia los lados y haz clic para ampliarlas. Los ejemplos están en inglés.

<link rel="stylesheet" href="../_media/screenshots/desktop-2/gallery.css">

<div class="desktop-gallery" tabindex="0" style="--previous:'Imagen anterior';--next:'Imagen siguiente'">
  <figure>
    <img src="../_media/screenshots/desktop-2/en/tasks.png" alt="Consulta tus listas, tareas, plazos y recompensas en la pantalla principal.">
    <figcaption>Consulta tus listas, tareas, plazos y recompensas en la pantalla principal.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/steam-use.png" alt="Revisa los efectos antes de usar tu vale para jugar en Steam.">
    <figcaption>Revisa los efectos antes de usar tu vale para jugar en Steam.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/steam-editor.png" alt="Combina Steam con una cuenta atrás de 30 minutos.">
    <figcaption>Combina Steam con una cuenta atrás de 30 minutos.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/feeling.png" alt="Abre el detalle de una reflexión para copiarla o compartirla como tarjeta.">
    <figcaption>Abre el detalle de una reflexión para copiarla o compartirla como tarjeta.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/connection.png" alt="Si falla la conexión automática, introduce la IP del servicio que aparece en LifeUp Cloud.">
    <figcaption>Si falla la conexión automática, introduce la IP del servicio que aparece en LifeUp Cloud.</figcaption>
  </figure>
</div>

<small>Steam™ (Valve) — <a href="https://fontawesome.com/icons/steam?f=brands">Font Awesome Free 6.7.2</a> / Fonticons, Inc. / <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> / SVG → PNG, #173e61</small>

### Abrir Steam con un vale :id=desktop_effects

En la **Tienda**, crea o edita un vale de Steam y abre la pestaña **Efectos de escritorio**. Añade la acción de abrir una aplicación, elige la instalación de Steam en este ordenador y añade una cuenta atrás de `30` minutos. Usa las flechas para cambiar el orden. **Probar** ejecuta la acción de verdad, así que Steam se abre en este ordenador, pero no gasta el vale. Después **Guarda** el objeto completo y compra uno si lo necesitas. Si solo quieres que Steam se abra en tu ordenador, deja sin configurar el efecto de URL del teléfono.

1. En el **Inventario**, selecciona **Usar** en el vale. Solo se abre una ventana de confirmación sin gastarlo; los efectos de escritorio se muestran en modo de solo lectura.
2. Revisa la cantidad y los efectos y pulsa **Usar**. Cuando el teléfono confirme el uso, el ordenador abrirá Steam e iniciará la cuenta atrás. Al terminar oirás un sonido y verás un recordatorio. El juego sigue abierto.

Comprar por sí solo nunca ejecuta los efectos. Se ejecutan una vez por cada uso confirmado en este ordenador, aunque uses varios vales a la vez. Usarlos en el teléfono u otro ordenador no activa nada aquí. Los efectos del teléfono se mantienen, así que evita abrir la misma URL dos veces.

Actualiza LifeUp y LifeUp Cloud para que `item.profile_guard` vincule los ajustes locales al perfil y al objeto correctos. Las versiones anteriores conservan las funciones básicas. La cuenta atrás es independiente del Pomodoro del teléfono. Mantén LifeUp Desktop abierto hasta que termine.

Un vale de estudio puede abrir una aplicación local, una página HTTP(S), un archivo, una carpeta o una nota de Obsidian mediante un enlace de aplicación compatible. También puedes mostrar un mensaje personalizado, ejecutar un atajo de macOS o enviar una solicitud HTTP POST a un webhook en la dirección de bucle local.

### Al terminar una tarea :id=desktop_activity

Consulta los niveles de tus atributos o explora la tienda para comprar objetos. En **Reflexiones**, abre las fotos a tamaño completo o exporta tus entradas a Markdown. En **Ajustes** encontrarás las funciones de escritorio, incluida una acción explícita que abre el repositorio público para personalización asistida por IA bajo [MITNC-1.0](https://github.com/Ayagikei/LifeUp-Desktop/blob/master/LICENSE); no se envían credenciales ni datos del usuario. El resumen muestra la tasa de tareas completadas y el tiempo de concentración del período elegido, además de gráficos opcionales de actividad cuando son compatibles: barras etiquetadas de ganancia/pérdida de EXP con el neto, y un gráfico de anillo de fuentes de objetos con leyenda de texto para las ganancias y cantidades de consumo separadas. Los días acumulados no cambian al filtrar por fecha. Si no se cargan los datos, comprueba que ambos dispositivos estén en la misma red Wi-Fi y que el servicio de LifeUp Cloud esté activo.

<br/>

## Descarga

Todos los paquetes de escritorio se publican en [LifeUp Desktop Releases](https://github.com/Ayagikei/LifeUp-Desktop/releases).

> [!WARNING]
> Antes de usar el escritorio, asegúrate de que LifeUp Cloud sea v2.0.0 o superior.<br/>
> Si usas la compilación de GitHub Releases, actualiza LifeUp Cloud en `Settings` → `Labs`.<br/>
> Si usas la compilación de Google Play, puedes actualizar desde [Google Play](https://play.google.com/store/apps/details?id=net.lifeupapp.lifeup.http) o [LifeUp SDK Releases](https://github.com/Ayagikei/LifeUp-SDK/releases/latest).<br/>
> Algunos navegadores pueden bloquear la descarga del instalador por política de seguridad. Elige **Conservar/Permitir** (el texto varía según el navegador) o usa otro gestor de descargas.

### Plataformas de instalación

<!-- tabs:start -->

#### **Windows**

- `LifeUp Desktop.msi`

> [!TIP]
> **Windows SmartScreen**<br/>
> El MSI no está firmado con EV en este momento, por lo que Windows puede mostrar una advertencia de «aplicación no reconocida».<br/>
> Tras confirmar que el archivo proviene del release oficial de GitHub, haz clic en **Más información → Ejecutar de todos modos**.

#### **Linux**

- Descarga desde [LifeUp Desktop Releases](https://github.com/Ayagikei/LifeUp-Desktop/releases) y usa `lifeup-desktop.deb`.

#### **macOS**

- Intel / x64: `LifeUp-Desktop-x64.dmg`
- Apple Silicon / ARM64: `LifeUp-Desktop-arm64.dmg`
- Las compilaciones para macOS aún no están completamente probadas; algunas funciones como **Auto Connect** pueden no estar disponibles.

> [!TIP]
> **Gatekeeper / firma en macOS**<br/>
> Las compilaciones actuales para macOS no están notarizadas. Puede aparecer una advertencia de «desarrollador no identificado».<br/>
> Puedes abrir el `.dmg`, mover la app a Aplicaciones y luego hacer clic derecho en la app y elegir **Abrir**,<br/>
> o ir a **Ajustes del sistema → Privacidad y seguridad** y hacer clic en **Abrir de todos modos**.<br/>
> Consulta la [guía oficial de Apple](https://support.apple.com/en-hk/guide/mac-help/mh40616/mac) para más detalles.

<!-- tabs:end -->

Si falta algún paquete temporalmente, vuelve a comprobar más tarde. Los recursos del release pueden seguir subiéndose.

<br/>

## Cómo usar

### Configuración inicial

#### Requisitos previos

- El teléfono y el escritorio deben estar en la misma LAN (por ejemplo, la misma Wi-Fi).
- <del>Si tu red es compleja, prueba primero si el escritorio puede hacer ping a la IP del teléfono.</del>
  - Las versiones recientes del escritorio admiten detección automática de la IP del teléfono, así que esto suele ser innecesario.

#### En el teléfono

1. Actualiza LifeUp a la última versión.
2. En LifeUp, abre `Settings` → `Labs` e instala **LifeUp Cloud**.
3. Abre LifeUp Cloud y concede los permisos necesarios:
   - Permiso de ventana flotante / dibujar sobre otras apps
   - Permiso de lectura de datos de LifeUp
4. Toca **Start Service** en LifeUp Cloud. Al terminar la cuenta atrás, el ordenador emite un sonido y muestra un aviso.

**Configuración adicional recomendada**

- Realiza la configuración de compatibilidad tanto en LifeUp como en LifeUp Cloud, y desactiva la optimización de batería para reducir cierres en segundo plano.
- Si usas MIUI (Xiaomi/Redmi), permite **Display UI in background** para ambas apps.
- Mantén LifeUp y LifeUp Cloud en ejecución.

#### En el escritorio

1. Instala la app de escritorio desde el paquete del release.
2. En los ajustes del escritorio, introduce la IP del servicio que muestra LifeUp Cloud.
   - En el escritorio v1.1.0+, puedes probar **Auto Connect**.
3. Si todo está configurado correctamente, deberías poder ver los datos de LifeUp en el escritorio.
   - Si falla, revisa la configuración adicional anterior.

### Uso posterior

1. Abre LifeUp y LifeUp Cloud en el teléfono.
2. Toca **Start Service** en LifeUp Cloud.
3. Inicia el cliente de escritorio.

<br/>

## Preguntas frecuentes

<details>
<summary>¿Puedo añadir Tareas desde el escritorio?</summary>

Sí. La compilación actual del escritorio admite la creación básica de Tareas.

Sin embargo, aún no están disponibles en el escritorio todas las opciones avanzadas de Tareas de la app. Para configuraciones complejas, usa la app móvil o llama a las API mediante LifeUp Cloud.

</details>

<details>
<summary>Pulsé «Request LifeUp Permission» en LifeUp Cloud, pero no pasó nada / API not found.</summary>

1. Si no pasa nada, es posible que ya lo hayas concedido.
2. Si aparece API not found, únete a la beta de miembros y actualiza LifeUp a la última versión beta.

</details>

<details>
<summary>Tras bloquear el teléfono un rato, el escritorio ya no puede leer datos.</summary>

Realiza la configuración de compatibilidad tanto en LifeUp como en LifeUp Cloud.

</details>

<details>
<summary>Cuando LifeUp y LifeUp Cloud están en segundo plano, algunas API no se ejecutan.</summary>

> Esto normalmente no afecta al uso básico del escritorio, pero puede afectar a llamadas API personalizadas.

Asegúrate de que LifeUp Cloud tenga permiso de ventana flotante/dibujar sobre otras apps.

Si usas MIUI (Xiaomi/Redmi), activa también el permiso **Display UI in background** para ambas apps.

</details>

<details>
<summary>La instalación en Windows falla con `Failed to launch JVM`.</summary>

Referencia: [Issue #2](https://github.com/Ayagikei/LifeUp-Desktop/issues/2)

Suele estar relacionado con la configuración local de accesibilidad de la JVM.

Una solución habitual es comentar estas líneas en `~/.accessibility.properties`:

```txt
# assistive_technologies=com.sun.java.accessibility.AccessBridge
# screen_magnifier_present=true
```

Tras editar, reinicia la app y prueba de nuevo.

> `~` significa el directorio personal de tu usuario.

</details>

<br/>

## Contribución

El código fuente de LifeUp Desktop está disponible bajo [MITNC-1.0](https://github.com/Ayagikei/LifeUp-Desktop/blob/master/LICENSE), no bajo la licencia MIT estándar. Consulta las condiciones antes de modificar o redistribuir el código. Las fuentes, los iconos y otros recursos tienen sus propias condiciones.

Código fuente:

- [Ayagikei/LifeUp-SDK](https://github.com/Ayagikei/LifeUp-SDK)
- [Ayagikei/LifeUp-Desktop](https://github.com/Ayagikei/LifeUp-Desktop)
