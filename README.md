# Paletrack · Localización y control de palets

**Paletrack** es un módulo de *pallet tracking* para almacenes: sabe en todo momento **dónde está cada palet**, **quién lo ha movido**, **de dónde vino y a dónde fue**, y controla los **palets vacíos** como lo que son: un activo con coste.

No sustituye al SGA (sistema de gestión de almacén): se conecta a él como una extensión y se ocupa de lo que el SGA no suele controlar bien, la localización física de los palets y los envases.

![Inicio](docs/capturas/02-inicio.png)

---

## El problema

En un almacén se pierden palets: se dejan en un hueco distinto al registrado, no se escanean bien o se intercambian con los transportistas sin control. Cada palet perdido cuesta la mercancía que lleva, el tiempo de buscarlo y, en el caso de los palets EUR o de plástico, el propio envase.

## Qué hace

| Área | Funciones |
|---|---|
| **Localización** | Plano real del almacén (pasillos A–D, rack izquierdo impar / derecho par, niveles 00–03, 720 ubicaciones). Estado de cada hueco en tiempo real. |
| **Escaneo** | Lector de mano o PDA (modo teclado) en cualquier pantalla, lectura desde foto con el móvil, **terminal de escaneo** para carretilleros y **etiquetas de ubicación** con código de barras. |
| **Recepciones** | Remitente, transportista, matrícula, albarán y muelle. Avisos de llegada del SGA. Se respeta la etiqueta SSCC del remitente o se genera una propia (GS1-128). |
| **Expediciones** | Destinatario, transportista, matrícula, albarán/CMR y precinto. Selección de palets por FEFO, control de propietario y albarán de salida. |
| **Trazabilidad** | Cada movimiento con número de documento, fecha, usuario, origen y destino. |
| **Palets perdidos** | Detección (palets sin escanear > 7 días), incidencia con **plan de búsqueda** por cercanía que se ejecuta en la PDA, y baja con motivo. |
| **Inventario cíclico** | Recuento por rack cada 30 días y exactitud de inventario (IRA). |
| **Palets vacíos (envases)** | Tipos (EUR, americano, medio, plástico, CHEP, LPR, desechable), compras y coste medio, inspección y clasificación (A/B/C, reparar, desechar), reparaciones, cargos por palets no aptos y **cuenta de palets por empresa**. |
| **Palets identificados** | Palets de plástico seguidos uno a uno con su etiqueta GRAI: en almacén, con carga, en cliente, retorno vencido. |
| **Tareas para la PDA** | La oficina decide qué ubicar, trasladar, verificar o revisar; el operario lo ejecuta en la PDA escaneando la etiqueta del palet y la del hueco. Nada físico se da por hecho sin una lectura. |
| **Usuarios y acceso** | Web de presentación con inicio de sesión (usuario y contraseña). El administrador crea las cuentas, elige rol, módulos permitidos y si cada persona entra al programa completo o directamente a la PDA. Cambio de contraseña obligatorio en el primer acceso. |
| **Integración SGA** | Modo módulo o independiente, qué sistema manda en cada dato, eventos (webhooks), API REST, PDA y exportación/importación CSV. |

## Conceptos clave

- **La carga y el palet son dos cosas.** La etiqueta **SSCC** identifica la *unidad de carga* (palet + mercancía): se pega por duplicado en dos caras y se tira al descargar. El **palet físico** se controla aparte: por cantidad, tipo y estado (EUR, americano…) o uno a uno con **GRAI** si es propio y retornable (plástico).
- **No es un inventario de productos.** Paletrack cuenta palets, no cajas. El contenido (referencia, lote, caducidad) viene del SGA y sirve para saber qué lleva cada palet, dónde colocarlo, qué sale antes y cuál buscar primero si se pierde.
- **Ubicación `B-07-02`** = pasillo B, posición 07 (impar = rack izquierdo), nivel 02. Nivel 00 = suelo. Cabecera 01/02 junto al muelle, fondo 47/48.

## Probarlo

La aplicación es un único archivo `index.html`, sin servidor ni instalación.

1. Abre `index.html` en el navegador (o la versión publicada con GitHub Pages).
2. Inicia sesión con una cuenta de ejemplo:

| Perfil | Usuario | Contraseña | Entra a |
|---|---|---|---|
| Administrador | `admin` | `Paletrack2026` | Programa completo (pide cambiar la contraseña) |
| Jefa de almacén | `mruiz` | `1234` | Programa |
| Recepción | `cmolina` | `1234` | Programa |
| Control de stock | `aperez` | `1234` | Programa |
| Operario | `jortega` | `1234` | PDA |
   - **Marta Ruiz** — Administradora (lo ve todo)
   - **Carlos Molina** — Recepción y expedición
   - **Andrés Pérez** — Control de stock
   - **Javier Ortega / Lucía Sanz** — Operarios (solo terminal de escaneo)
3. Pulsa **?** (arriba a la derecha) en cualquier pantalla para ver la ayuda y el tutorial guiado.

**Para una demostración rápida:** abre *Incidencias*, entra en una y pulsa *Revisar hueco* en el plan de búsqueda: el palet perdido aparece en uno de esos huecos y la incidencia se resuelve sola.

## Capturas

| | |
|---|---|
| ![Plano](docs/capturas/04-plano-pasillo.png) | ![Ficha de palet](docs/capturas/06-ficha-palet.png) |
| ![Terminal](docs/capturas/08-terminal.png) | ![Búsqueda de palet perdido](docs/capturas/10-busqueda-palet.png) |
| ![Parque de palets](docs/capturas/11-parque-palets.png) | ![Integración SGA](docs/capturas/13-integracion-sga.png) |

## Arquitectura (prototipo)

- **Frontend:** HTML, CSS y JavaScript sin dependencias. Una sola página con rutas por hash (`#plano`, `#palet-<SSCC>`…).
- **Datos:** se generan datos de demostración coherentes (≈600 palets, 19 empresas, historial) y se guardan en el `localStorage` del navegador.
- **Códigos de barras:** generador propio GS1-128 (Code 128 con FNC1) para SSCC `(00)` y GRAI `(8003)`, y Code 128 para ubicaciones. Lectura desde foto con [ZXing](https://github.com/zxing-js/library), cargado solo cuando se usa.
- **Integración:** la pantalla de integración documenta eventos y API; en el prototipo no se conecta a ningún SGA real.

## Limitaciones del prototipo

- Los datos y los usuarios se guardan en el navegador de cada persona: no se comparten entre dispositivos y las contraseñas, aunque no se guardan en claro, no tienen la seguridad de un sistema real con servidor.
- La cámara se usa mediante foto (no vídeo en directo).
- La integración con SGA y la impresión de etiquetas están simuladas. En la PDA hay un botón «Simular lectura (demo)» porque en la demostración no hay etiquetas físicas.

## Hoja de ruta

1. Backend con base de datos y API REST real (autenticación, multiusuario, auditoría).
2. Conectores para SGA concretos y eventos en tiempo real.
3. App de terminal para PDA Android con lectura continua por cámara.
4. Lectura RFID como ampliación futura (hoy todo funciona con código de barras).
5. Impresión directa de etiquetas en impresoras térmicas (ZPL).

## Estructura

```
index.html          Aplicación completa
docs/capturas/      Capturas de pantalla
```

## Créditos

Proyecto académico de logística. Desarrollado con la ayuda de un asistente de IA (Claude, de Anthropic). Las empresas, productos y datos de la demostración son ficticios.
