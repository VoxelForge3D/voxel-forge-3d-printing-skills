![Voxel Forge 3D Printing Skills](assets/banner.png)

# Voxel Forge 3D Printing Skills

[English](README.md) · **Español** · [Instalación](INSTALL.es.md) · [v0.1.1](CHANGELOG.md) · [Voxel Forge](https://voxelforge.org/)

Elige según la pieza que tienes entre manos. Cada paquete funciona por separado con Codex y Google Antigravity.

## Elige por dónde empezar

| Punto de partida | Skill | Ejemplo | Descarga |
|---|---|---|---|
| Fotos, medidas o CAD | **[Mechanical Design](https://github.com/VoxelForge3D/voxel-forge-mechanical-design/blob/main/README.es.md)** | Bieleta paramétrica en FreeCAD | [ZIP](https://github.com/VoxelForge3D/voxel-forge-mechanical-design/releases/download/v0.1.1/voxel-forge-mechanical-design-v0.1.1.zip) |
| Fotos, boceto o malla | **[Organic Modeling](https://github.com/VoxelForge3D/voxel-forge-organic-modeling/blob/main/README.es.md)** | Calabaza esculpida en Blender | [ZIP](https://github.com/VoxelForge3D/voxel-forge-organic-modeling/releases/download/v0.1.1/voxel-forge-organic-modeling-v0.1.1.zip) |
| STL o 3MF con o sin color | **[Model Splitter](https://github.com/VoxelForge3D/voxel-forge-model-splitter/blob/main/README.es.md)** | Faro de seis piezas con encastres | [ZIP](https://github.com/VoxelForge3D/voxel-forge-model-splitter/releases/download/v0.1.1/voxel-forge-model-splitter-v0.1.1.zip) |

Cada ZIP incluye su instalador, ejemplos, scripts y guías. Para empezar sin un programa CAD, prueba **Model Splitter** con el faro incluido.

![Faro con las seis piezas montadas y separadas](assets/lighthouse.png)

[Descargar el ejemplo 3D interactivo](https://github.com/VoxelForge3D/voxel-forge-model-splitter/releases/download/v0.1.1/Lighthouse.html) · Abre el HTML localmente. Arrastra para girar y usa el deslizador para ver el montaje.

## Instalación en Windows

1. Instala [Codex](https://developers.openai.com/codex/quickstart/) o [Antigravity](https://antigravity.google/download) y [uv](https://docs.astral.sh/uv/getting-started/installation/) o Python 3.10 o superior con pip. La [guía completa](INSTALL.es.md) incluye enlaces y configuración.
2. Descomprime el ZIP de la skill fuera de las carpetas del asistente. Abre PowerShell donde está `SKILL.md`. La primera descarga de dependencias necesita conexión.
3. Elige **un** comando según el asistente que uses.

```powershell
.\install.cmd codex
.\install.cmd antigravity
.\install.cmd both
```

El instalador prepara un entorno de Python aislado para cada skill y lo comparte entre ambos asistentes. Los programas CAD y los laminadores se instalan aparte. Reinicia el asistente o abre una sesión nueva después de instalar.

## Prueba el ejemplo

```powershell
.\run.cmd doctor
.\run.cmd demo demo
```

Ejecuta estos comandos desde la carpeta descomprimida de la skill. Busca `Dependencies OK`. La prueba crea una carpeta nueva. Para repetirla, usa otro nombre de salida.

> Indica la pieza, las medidas, el material y la impresora. Para estimar la escala, incluye una foto con una regla en el mismo plano que la pieza.

## Antes de imprimir

Ejecuta `.\run.cmd profiles` y adapta una copia de un perfil JSON a tu volumen de impresión, márgenes, boquilla, ancho de línea, material y holgura. Revisa la orientación frente a la carga real. Inspecciona las capas y comprueba físicamente los ajustes críticos.

El laminado automático admite perfiles locales compatibles de Anycubic Slicer Next. Se detectan OrcaSlicer, PrusaSlicer, Bambu Studio y Cura para usarlos manualmente. Fusion MCP es opcional. Las herramientas nunca envían trabajos a imprimir.

---

Software e instrucciones · [MIT](LICENSE) · [Identidad visual](BRAND.md) · [Voxel Forge](https://voxelforge.org/) · Santa Cruz de la Sierra, Bolivia
