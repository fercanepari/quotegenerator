# 🌾 Cotizador de Seguros Agro — Demo

Demo interactiva de cotizador de seguros agrícolas en una sola página.

El productor puede:
- Delimitar su campo dibujando un polígono sobre un mapa satelital
- Elegir cultivo, campaña, rendimiento y precio estimado
- Seleccionar tipo de cobertura y franquicia
- Obtener una cotización instantánea (tarifas de demostración)

## 🔗 Demo en vivo

**[Abrir cotizador](https://TU-USUARIO.github.io/cotizador-agro-demo/)**

> Reemplazá `TU-USUARIO` por tu usuario de GitHub.

## ✨ Características

- Mapa con capa satelital (Esri World Imagery)
- Dibujo, edición y borrado de lotes (Leaflet.draw)
- Cálculo automático de área en hectáreas
- Cultivos: soja, maíz, trigo, girasol, cebada, sorgo
- Coberturas: granizo, sequía paramétrica, multirriesgo, helada
- Interfaz responsive (funciona en celular y escritorio)
- Sin build: solo HTML, CSS y JavaScript

## 🚀 Cómo usarlo

1. Abrí la demo
2. Usá la herramienta de **polígono** (lápiz) en el mapa para dibujar el lote
3. Completá cultivo, rendimiento, precio y cobertura
4. Hacé clic en **Generar cotización**

## ⚠️ Aviso

Esta es una **demo ilustrativa**. Las tarifas, condiciones y resultados no corresponden a una póliza real ni a una cotización oficial.

## 🛠️ Tecnologías

- [Leaflet](https://leafletjs.com/) — mapas
- [Leaflet.draw](https://leaflet.github.io/Leaflet.draw/) — dibujo de polígonos
- Esri World Imagery — capa satelital
- HTML + CSS + JS vanilla (sin frameworks ni build)

## 📦 Cómo publicar / actualizar

1. Editá `index.html`
2. Subí los cambios al repositorio
3. GitHub Pages se actualiza automáticamente

```bash
git add index.html
git commit -m "Actualización demo"
git push
