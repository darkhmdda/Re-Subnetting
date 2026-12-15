<div align="center">

<img src="docs/readme/banner.svg" alt="Re:Subnetting — Laboratorio de subnetting IPv4, paso a paso" width="100%">

<br>

<a href="https://darkhmdda.github.io/Re-Subnetting/"><img src="https://img.shields.io/badge/%E2%96%B6%20Abrir%20la%20demo-f07828?style=for-the-badge&labelColor=17191f" alt="Abrir la demo" height="38"></a>

<br><br>

<a href="LICENSE"><img src="https://img.shields.io/badge/licencia-MIT-ffad62?style=flat-square&labelColor=22252d" alt="Licencia: MIT"></a>
<img src="https://img.shields.io/badge/HTML5-22252d?style=flat-square&logo=html5&logoColor=f07828" alt="HTML5">
<img src="https://img.shields.io/badge/CSS3-22252d?style=flat-square&logo=css&logoColor=f07828" alt="CSS3">
<img src="https://img.shields.io/badge/JavaScript-22252d?style=flat-square&logo=javascript&logoColor=f07828" alt="JavaScript">
<img src="https://img.shields.io/badge/%E2%9C%93-sin%20instalaci%C3%B3n-22252d?style=flat-square&labelColor=f07828" alt="Sin instalación">

<br><br>

**Re:Subnetting** es un laboratorio web para resolver, practicar y autoevaluar ejercicios de subnetting IPv4 (classful y CIDR).<br>
Escribe una dirección de red y obtén la clase, las máscaras, los bits, la tabla de subredes y el procedimiento completo.

</div>

<br>

<p align="center">
  <img src="docs/readme/vitrina.webp" alt="Re:Subnetting en escritorio y en teléfono: resultados en modo automático y constructor de la máscara en binario" width="100%">
</p>

<img src="docs/readme/divider.svg" alt="" width="100%">

## ✨ Lo que lo hace especial

<table>
<tr>
<td width="50%" valign="top">

### 🧮 Dos modos, un mismo ejercicio
En **Manual** escribes tus cálculos y los compruebas; en **Automático** la app los resuelve y te explica el procedimiento paso a paso.

</td>
<td width="50%" valign="top">

### ✅ Autoevaluación al instante
«Comprobar respuestas» marca cada campo en **verde** o **rojo** y da el desglose: clase 1/1, cálculos 6/6 y preguntas 4/4.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔢 Máscara en binario interactiva
Los 32 bits en 4 octetos con sus pesos (128…1). Enciende los bits de subred y mira cómo cambian el valor decimal y el prefijo `/n`.

</td>
<td width="50%" valign="top">

### 📄 Modo Examen sobre tu PDF
Carga la hoja de ejercicios, resuelve cada problema y descarga **la misma hoja** con tus respuestas y el procedimiento escritos encima.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📋 Copiar con un clic
Haz clic en una red, una difusión, un rango o la máscara construida y se copia al portapapeles con el aviso «¡Copiado!».

</td>
<td width="50%" valign="top">

### 🖨️ Impresión limpia
«Imprimir / Guardar PDF» quita botones y controles, pasa a fondo blanco y deja en la tabla solo las subredes de las preguntas.

</td>
</tr>
</table>

<img src="docs/readme/divider.svg" alt="" width="100%">

## 🧭 Qué puedes resolver

| Tipo de ejercicio | Datos | Qué calcula |
| :--- | :--- | :--- |
| **Subredes útiles (NSU)** | IP y NSU | Los bits mínimos de subred, conservando al menos 2 bits para hosts |
| **Hosts útiles (NHU)** | IP y NHU | Los bits de host necesarios; el resto se usa para subredes |
| **Ambos (NSU + NHU)** | IP, NSU y NHU | Si los dos requisitos caben a la vez en la clase, o avisa de que no hay máscara válida |
| **Notación CIDR (/n)** | IP y prefijo | La máscara equivalente y la distribución de subredes y hosts (de `/clase` a `/30`) |

Y con cualquiera de ellos obtienes:

| Resultado | Dónde |
| :--- | :--- |
| Clase, MSD, MSA, NTS, NTSU, NTH, NTHU y NBT | Sección 03 · tarjetas de resultados |
| Procedimiento explicado en 7 pasos | Sección 03 · modo automático |
| Máscara en binario y calculadora 2ⁿ | Sección 04 |
| Tabla de subredes (red, difusión, rango, asignables, estado) | Sección 05 |
| Cuatro preguntas sobre subredes útiles concretas | Sección 06 |
| Hoja de examen PDF rellenada con respuestas y procedimiento | Modo Examen |

<details>
<summary><b>📚 Ver la lista completa de funciones</b></summary>

<br>

**01 · Datos del problema**
- Validación de la IP: cuatro octetos entre 0 y 255, primer octeto distinto de 0, y aviso si es de clase D o E.
- Cuatro tipos de ejercicio: NSU, NHU, Ambos y CIDR, con un texto que explica qué hará cada uno.
- Botón «Cargar ejemplo» con un ejercicio listo para practicar (192.10.10.0, 14 subredes).

**02 · Tabla de clases IP**
- Referencia de las clases A a E con su primer octeto, su máscara por defecto y su uso.

**03 · Lo que pide el ejercicio**
- En manual, al elegir la clase se rellena la MSD como ayuda; los otros siete campos quedan para ti.
- En automático, tarjetas con todos los resultados (la MSA y el NBT destacados) y el procedimiento paso a paso.

**04 · Parte práctica**
- Constructor de la máscara bit a bit: los bits de la clase quedan fijos y el resto se puede encender o apagar.
- Muestra la máscara que estás construyendo, su prefijo actual y el prefijo esperado según el ejercicio.
- Calculadora rápida de 2ⁿ y 2ⁿ − 2 para exponentes de 0 a 30.

**05 · Tabla de direcciones**
- Elige la subred inicial, cuántas filas mostrar y si quieres ver solo las subredes útiles.
- Cada subred indica si es **Útil** o **Reservada** (subred cero y subred de todos unos).

**06 · Preguntas**
- Cuatro preguntas: rango de hosts, número de subred, difusión y direcciones asignables.
- El número de subred de cada pregunta se limita al total de subredes útiles del ejercicio.
- «Comprobar respuestas» evalúa cada campo por separado; la MSD es informativa y no cuenta.

**Modo Examen**
- Lee la hoja PDF y detecta cada «Problema N» con su IP, el tipo de ejercicio y las cuatro preguntas.
- Navega entre problemas, guarda cada uno y recupera lo guardado si cierras la pestaña (se guarda en tu navegador).
- Escribe nombre, grupo y fecha en la portada, y las respuestas y el procedimiento (con su tabla) en cada problema.
- Coloca el texto a partir de las etiquetas impresas en la hoja, con ajuste fino horizontal y vertical y vista previa.
- Funciona con hojas que usan las mismas etiquetas que espera la app («Clase:», «Máscara de subred (adaptada):», «1. ¿…», «Muestre aquí su procedimiento»…).

**Impresión**
- Oculta la barra superior, los botones y los controles, y adapta el diseño a papel.
- En la tabla deja solo las subredes que aparecen en las preguntas, y propone un nombre de archivo con la IP y el modo.

</details>

<img src="docs/readme/divider.svg" alt="" width="100%">

## 📄 Modo Examen

<p align="center">
  <img src="docs/readme/modo-examen.webp" alt="Modo Examen: el laboratorio con los problemas cargados y la hoja PDF completada con respuestas y procedimiento" width="100%">
</p>

1. Pulsa **Cargar PDF Examen** y elige la hoja de ejercicios.
2. Escribe tu nombre, grupo y fecha, y elige un problema: sus datos pasan solos al laboratorio.
3. Resuélvelo (en manual o en automático) y pulsa **Guardar en el examen**. Repite con cada problema.
4. Revisa con **Vista previa** y pulsa **Descargar PDF completado**.

> [!NOTE]
> El Modo Examen carga dos librerías de PDF desde internet, así que necesita conexión. Todo lo demás funciona en el navegador sin enviar datos a ningún servidor.

<img src="docs/readme/divider.svg" alt="" width="100%">

## 🚀 Empezar

<table>
<tr>
<td width="50%" valign="top">

### 🌐 Úsalo en línea
Abre **[darkhmdda.github.io/Re-Subnetting](https://darkhmdda.github.io/Re-Subnetting/)** en cualquier navegador moderno, en computadora o en el teléfono. No hace falta cuenta ni instalación.

</td>
<td width="50%" valign="top">

### 💾 Úsalo sin conexión
Descarga el proyecto con **Code → Download ZIP**, descomprímelo y abre `index.html`. Todo funciona sin internet salvo el Modo Examen.

</td>
</tr>
</table>

<details>
<summary><b>🛠️ Desarrollo</b></summary>

<br>

No hay dependencias que instalar ni paso de compilación: es HTML, CSS y JavaScript puros.

```bash
git clone https://github.com/darkhmdda/Re-Subnetting.git
```

```bash
cd Re-Subnetting
```

```bash
python3 -m http.server 8000
```

Después abre `http://localhost:8000`. Puedes usar cualquier otro servidor estático.

**Estructura**

```text
Re-Subnetting/
├── index.html     # Secciones 01–06, Modo Examen y accesibilidad
├── styles.css     # Tema oscuro, diseño adaptable y reglas de impresión
├── app.js         # Cálculo IPv4, comprobación, tabla, preguntas y Modo Examen
├── logo.png       # Logotipo
├── favicon.png    # Icono de la pestaña
├── .nojekyll      # Publica los archivos tal cual en GitHub Pages
├── LICENSE        # Licencia MIT
└── docs/readme/   # Imágenes de este README
```

**Fórmulas** (convención académica de RFC 950: se excluyen la subred cero y la de todos unos)

| Parámetro | Sigla | Fórmula |
| :--- | :---: | :--- |
| No. total de subredes | `NTS` | 2<sup>NBT</sup> |
| No. total de subredes útiles | `NTSU` | 2<sup>NBT</sup> − 2 |
| No. total de hosts | `NTH` | 2<sup>bits de host</sup> |
| No. total de hosts útiles | `NTHU` | 2<sup>bits de host</sup> − 2 |
| Salto de red | — | 2<sup>bits de host</sup> |

**Publicar en GitHub Pages:** Settings → Pages → *Deploy from a branch* → rama `main`, carpeta `/ (root)`.

</details>

<img src="docs/readme/divider.svg" alt="" width="100%">

## 🎨 Identidad visual

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme/logo-oscuro.png">
    <img src="docs/readme/logo-claro.png" alt="Logotipo de Re:Subnetting" width="420">
  </picture>
</p>

<p align="center">
  <img src="docs/readme/colores.svg" alt="Paleta: naranja primario #F07828, naranja claro #FFAD62, carbón #17191F, grafito #22252D, verde #65C784 y coral #FF7777" width="100%">
</p>

Un «Re:» con serifa en naranja junto a «Subnetting», sobre un tema oscuro de carbón y grafito. El naranja marca lo importante (la MSA, el NBT, los bits que tomas); el verde y el coral solo aparecen al comprobar respuestas.

<img src="docs/readme/divider.svg" alt="" width="100%">

## 📜 Licencia

Distribuido bajo la **licencia MIT**: puedes usar, copiar, modificar y compartir el código, también con fines comerciales, siempre que conserves el aviso de copyright y el texto de la licencia. Consulta el archivo [`LICENSE`](LICENSE).

<br>

<div align="center">

<img src="favicon.png" alt="Re:" width="64">

**Re:Subnetting** · porque cada bit cuenta, y cada subred también.

<sub>Las capturas usan datos inventados: direcciones de ejemplo, un examen de demostración generado por código y la alumna ficticia «Valeria Torres».</sub>

</div>
