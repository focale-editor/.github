<p align="center">
  <a href="https://focale-editor.app">
    <img
      src="https://raw.githubusercontent.com/focale-editor/website/main/public/images/social/og-image.png"
      alt="Focale — an advanced image editor that runs entirely on your machine"
      width="100%"
    >
  </a>
</p>

<p align="center">
  <a href="https://focale-editor.app">
    <img src="https://img.shields.io/badge/Website-focale--editor.app-007cf9?style=flat-square" alt="Focale website">
  </a>
  <a href="https://focale-editor.app/#downloads">
    <img src="https://img.shields.io/badge/Status-public_alpha-181f33?style=flat-square" alt="Public alpha available">
  </a>
  <a href="https://pub.dev/publishers/focale-editor.app/packages">
    <img src="https://img.shields.io/badge/Packages-pub.dev-007cf9?style=flat-square&amp;logo=dart&amp;logoColor=white" alt="Focale packages on pub.dev">
  </a>
</p>

<p align="center">
  <strong>A modern, local-first raster image editor for Linux, Windows and macOS.</strong>
  <br>
  Layers, masks, non-destructive adjustments, filters and layer effects — without sending your work anywhere.
</p>

## A serious editor, without the cloud

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>Local by design</h3>
      <p>Your documents stay on your disk. Focale opens, edits and saves them locally — no upload required.</p>
    </td>
    <td width="33%" valign="top">
      <h3>Built for real work</h3>
      <p>Layers and groups, masks, blend modes, re-editable adjustments, filters and a complete layer-effects stack.</p>
    </td>
    <td width="33%" valign="top">
      <h3>At home everywhere</h3>
      <p>One editor across Linux, Windows and macOS, with support for the Photoshop files and presets you already own.</p>
    </td>
  </tr>
</table>

## Familiar where it matters

Focale keeps the workspace experienced editors already know — document tabs, a full tool rail, a precise canvas, and dockable panels for layers, channels, paths, history and swatches.

<p align="center">
  <a href="https://focale-editor.app/#preview">
    <img
      src="https://github.com/focale-editor/website/blob/main/public/images/screenshots/en/dark/01-editor.webp"
      alt="Focale editor screenshot"
      width="100%"
    >
  </a>
  <br>
  <sub>The interface is still evolving with every alpha release.</sub>
</p>

## Try the public alpha

The first public alpha of Focale is available for Windows, macOS and Linux. Expect rough edges — and once installed, Focale auto-updates and offers new versions as soon as they are released.

<p align="center">
  <a href="https://focale-editor.app/#downloads"><strong>Download Focale&nbsp; →</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/focale-editor/get-focale/releases"><strong>Release notes&nbsp; →</strong></a>
</p>

On Linux, you can also install it from a terminal:

```bash
curl -fsSL https://get.focale-editor.app/install.sh | bash
```

## Help shape Focale

Found a bug, missing a feature or have an idea for a better workflow?
[Focale Community](https://github.com/focale-editor/community) brings together
bug reports, feature requests, improvements and questions about the editor,
website and downloads. Feedback in English and French is welcome.

## The open-source foundation

Alongside the editor, the libraries that power its formats, color management, imaging algorithms, creative input and platform integration are developed in the open, together with distribution and community projects.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><code>01</code>&nbsp; Formats &amp; codecs</h3>
      <p>
        <a href="https://github.com/focale-editor/imcodec"><strong>imcodec</strong></a>
        · <a href="https://github.com/focale-editor/imcodec-native"><strong>imcodec-native</strong></a><br>
        <sub>Pure Dart codecs for BMP, GIF, ICO, ICNS, JBIG2, JPEG, JPEG XL, OpenEXR, PNG, QOI, TGA, TIFF and WebP. Optional native and WebAssembly codecs add AVIF and HEIF/HEIC support and accelerate select formats.</sub>
      </p>
      <p>
        <a href="https://github.com/focale-editor/animcodec"><strong>animcodec</strong></a><br>
        <sub>Animated raster codecs built on imcodec for editable frame sequences.</sub>
      </p>
      <p>
        <a href="https://github.com/focale-editor/rawkit"><strong>rawkit</strong></a><br>
        <sub>A reusable Dart SDK for importing and developing camera RAW images.</sub>
      </p>
      <p>
        <a href="https://github.com/focale-editor/photometadata"><strong>photometadata</strong></a><br>
        <sub>Read EXIF, IPTC-IIM and XMP metadata and edit XMP without recompressing the image.</sub>
      </p>
      <p>
        <a href="https://github.com/focale-editor/xcfkit"><strong>xcfkit</strong></a><br>
        <sub>Read, edit and write layered GIMP XCF documents in pure Dart, retaining layers, masks, editable content and metadata.</sub>
      </p>
      <p>
        <a href="https://github.com/focale-editor/zcodec"><strong>zcodec</strong></a>
        · <a href="https://github.com/focale-editor/zcodec-native"><strong>zcodec-native</strong></a><br>
        <sub>Pure Dart codecs for DEFLATE, zlib, GZIP, BZIP2, XZ, Zstandard, TAR and ZIP, with optional native and WebAssembly acceleration for select formats.</sub>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><code>02</code>&nbsp; Photoshop ecosystem</h3>
      <p>
        <a href="https://github.com/focale-editor/psdkit"><strong>psdkit</strong></a><br>
        <sub>A pure Dart PSD and PSB reader and writer.</sub>
      </p>
      <p>
        <a href="https://github.com/focale-editor/pscore"><strong>pscore</strong></a><br>
        <sub>Shared binary, descriptor, Adobe text-engine, PackBits and pattern codecs.</sub>
      </p>
      <p>
        <a href="https://github.com/focale-editor/abrkit"><strong>abrkit</strong></a>
        · <a href="https://github.com/focale-editor/cshkit"><strong>cshkit</strong></a>
        · <a href="https://github.com/focale-editor/patkit"><strong>patkit</strong></a><br>
        <sub>Codecs for Photoshop brush, custom-shape and pattern libraries.</sub>
      </p>
      <p>
        <a href="https://github.com/focale-editor/acvkit"><strong>acvkit</strong></a>
        · <a href="https://github.com/focale-editor/adjkit"><strong>adjkit</strong></a><br>
        <sub>Read and write Photoshop curves and adjustment presets, including Levels, Hue/Saturation and Channel Mixer.</sub>
      </p>
      <p>
        <a href="https://github.com/focale-editor/grdkit"><strong>grdkit</strong></a>
        · <a href="https://github.com/focale-editor/swatchkit"><strong>swatchkit</strong></a><br>
        <sub>Codecs for Photoshop gradients, Adobe color swatches, color tables and color books.</sub>
      </p>
      <p>
        <a href="https://github.com/focale-editor/aslkit"><strong>aslkit</strong></a>
        · <a href="https://github.com/focale-editor/shckit"><strong>shckit</strong></a><br>
        <sub>Photoshop layer styles and the contours that shape shadows, glows and bevels.</sub>
      </p>
      <p>
        <a href="https://github.com/focale-editor/atnkit"><strong>atnkit</strong></a><br>
        <sub>Read and write Photoshop action sets and inspect the steps in each recorded action.</sub>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><code>03</code>&nbsp; Vector &amp; document formats</h3>
      <p>
        <a href="https://github.com/focale-editor/illustratorkit"><strong>illustratorkit</strong></a><br>
        <sub>Illustrator containers, compressed native programs, source-preserving layer and path edits, and AI7 artwork creation in pure Dart.</sub>
      </p>
      <p>
        <a href="https://github.com/focale-editor/pdfcore"><strong>pdfcore</strong></a><br>
        <sub>Read, edit and write PDF pages, vector paths, text, images, forms and resources in pure Dart.</sub>
      </p>
      <p>
        <a href="https://github.com/focale-editor/svgkit"><strong>svgkit</strong></a><br>
        <sub>SVG and SVGZ editing with immutable snapshots, paths, transforms, styles, text and reusable resources.</sub>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><code>04</code>&nbsp; Image processing</h3>
      <p>
        <a href="https://github.com/focale-editor/panoramerge"><strong>panoramerge</strong></a><br>
        <sub>Pure Dart panorama registration, seam finding and multiband blending for RGB and CMYK rasters.</sub>
      </p>
      <p>
        <a href="https://github.com/focale-editor/dartface"><strong>dartface</strong></a><br>
        <sub>Offline frontal-face detection with image decoding and no machine-learning runtime.</sub>
      </p>
      <p>
        <a href="https://github.com/focale-editor/graphcut"><strong>graphcut</strong></a><br>
        <sub>A pure Dart maximum flow and minimum cut solver for separating foreground from background in images.</sub>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><code>05</code>&nbsp; Color &amp; typography</h3>
      <p>
        <a href="https://github.com/focale-editor/chromalib"><strong>chromalib</strong></a><br>
        <sub>Fast, typed ICC color transforms for Dart, powered by Little CMS.</sub>
      </p>
      <p>
        <a href="https://github.com/focale-editor/lutkit"><strong>lutkit</strong></a><br>
        <sub>Read, write and sample Adobe CUBE color lookup tables in pure Dart.</sub>
      </p>
      <p>
        <a href="https://github.com/focale-editor/deskfonts"><strong>deskfonts</strong></a><br>
        <sub>List installed fonts and load individual faces by family, weight and slant on Linux, macOS and Windows.</sub>
      </p>
      <p>
        <a href="https://github.com/focale-editor/textshaperlib"><strong>textshaperlib</strong></a><br>
        <sub>Contextual OpenType text shaping and original glyph contours for Dart, powered by HarfBuzz on native and browser targets.</sub>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><code>06</code>&nbsp; Creative input &amp; platform</h3>
      <p>
        <a href="https://github.com/focale-editor/stylet"><strong>stylet</strong></a><br>
        <sub>Cross-platform Flutter stylus input with pressure, tilt, barrel rotation, hover, buttons, double-tap and squeeze.</sub>
      </p>
      <p>
        <a href="https://github.com/focale-editor/imclipboard"><strong>imclipboard</strong></a><br>
        <sub>Read and write PNG images through the system clipboard across Flutter desktop, mobile and web.</sub>
      </p>
      <p>
        <a href="https://github.com/focale-editor/pickpick"><strong>pickpick</strong></a><br>
        <sub>Select a color anywhere on screen with native desktop and supported browser pickers.</sub>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><code>07</code>&nbsp; Editor widgets &amp; workflows</h3>
      <p>
        <a href="https://github.com/focale-editor/paneldock"><strong>paneldock</strong></a><br>
        <sub>Dock, float and resize tabbed panels in Flutter and restore saved workspace layouts.</sub>
      </p>
      <p>
        <a href="https://github.com/focale-editor/canvasguides"><strong>canvasguides</strong></a><br>
        <sub>Canvas rulers, draggable guides, grid snapping and equal spacing indicators.</sub>
      </p>
      <p>
        <a href="https://github.com/focale-editor/curvepad"><strong>curvepad</strong></a>
        · <a href="https://github.com/focale-editor/gradientpad"><strong>gradientpad</strong></a><br>
        <sub>Flutter editors for tone curves and gradients with draggable controls and precise numeric input.</sub>
      </p>
      <p>
        <a href="https://github.com/focale-editor/scrubfield"><strong>scrubfield</strong></a><br>
        <sub>Numeric fields with draggable labels, arithmetic expressions and unit conversions.</sub>
      </p>
      <p>
        <a href="https://github.com/focale-editor/undotree"><strong>undotree</strong></a><br>
        <sub>Branching undo and redo history that keeps alternative edits available.</sub>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><code>08</code>&nbsp; Distribution &amp; community</h3>
      <p>
        <a href="https://github.com/focale-editor/get-focale"><strong>get-focale</strong></a><br>
        <sub>Public downloads, releases and installation tools for Focale.</sub>
      </p>
      <p>
        <a href="https://github.com/focale-editor/tools"><strong>tools</strong></a><br>
        <sub>Browser tools that keep your files on your device: <a href="https://convert.focale-editor.app">Focale Convert</a> changes image formats, <a href="https://compress.focale-editor.app">Focale Compress</a> reduces image file sizes and <a href="https://booklet.focale-editor.app">Focale Booklet</a> turns PDFs into printable booklets and mini-zines.</sub>
      </p>
      <p>
        <a href="https://github.com/focale-editor/focale-web"><strong>focale-web</strong></a><br>
        <sub>The web distribution repository of Focale.</sub>
      </p>
      <p>
        <a href="https://github.com/focale-editor/flatpak"><strong>flatpak</strong></a><br>
        <sub>Official Linux Flatpak distribution with desktop integration and updates.</sub>
      </p>
      <p>
        <a href="https://github.com/focale-editor/community"><strong>community</strong></a><br>
        <sub>Bug reports, feature requests and questions about Focale, its website and downloads.</sub>
      </p>
    </td>
  </tr>
</table>

<p align="center">
  <a href="https://pub.dev/publishers/focale-editor.app/packages"><strong>Explore every package on pub.dev&nbsp; →</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/focale-editor/website"><strong>View the website source&nbsp; →</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/orgs/focale-editor/repositories"><strong>Browse all repositories&nbsp; →</strong></a>
</p>

---

<p align="center">
  <strong>The first public alpha is here.</strong><br>
  <sub>Download it, break it and tell us what you think.</sub><br><br>
  <a href="https://focale-editor.app/#downloads">Download Focale</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/focale-editor/community/issues/new/choose">Give feedback</a>
</p>

<p align="center">
  <sub>Made in Europe · Built for Linux, Windows and macOS</sub>
</p>
