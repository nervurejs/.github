<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nervurejs/nervure/main/docs/public/wordmark-dark.svg">
    <img src="https://raw.githubusercontent.com/nervurejs/nervure/main/docs/public/wordmark.svg" alt="nervure" width="340">
  </picture>
</p>

<p align="center"><b>JavaScript charts, maps, diagrams and icons for React, Vue, Svelte, Angular, Symfony, Laravel and plain HTML.</b><br>Drawn in SVG, animated, accessible, light and dark, with no dependency. Open source, MIT.</p>

<p align="center">
  <a href="https://nervurejs.github.io">Website</a> ·
  <a href="https://nervurejs.github.io/charts/">Gallery</a> ·
  <a href="https://nervurejs.github.io/editor">Editor</a> ·
  <a href="https://nervurejs.github.io/guide/install">Guide</a> ·
  <a href="https://nervurejs.github.io/compare/">Compare</a>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/nervure"><img src="https://img.shields.io/npm/v/nervure.svg?label=nervure&color=2a9d8f" alt="nervure on npm"></a>
  <a href="https://www.npmjs.com/package/nervure"><img src="https://img.shields.io/npm/dm/nervure.svg?color=2a9d8f" alt="Downloads"></a>
  <a href="https://packagist.org/packages/benmacha/ux-nervure"><img src="https://img.shields.io/packagist/v/benmacha/ux-nervure.svg?label=symfony&color=2a9d8f" alt="Symfony UX package"></a>
  <a href="https://packagist.org/packages/benmacha/laravel-nervure"><img src="https://img.shields.io/packagist/v/benmacha/laravel-nervure.svg?label=laravel&color=2a9d8f" alt="Laravel package"></a>
  <img src="https://img.shields.io/badge/license-MIT-2a9d8f.svg" alt="MIT">
</p>

## Projects

| | What it is | Install |
|---|---|---|
| **[nervure](https://github.com/nervurejs/nervure)** | Charts, maps and diagrams: lines, bars, finance, statistics, flows, Gantt, 3D, weather, energy, real estate, maps of 239 countries, dashboards, live data, exports, Mermaid import | `npm install nervure` |
| **[@nervure/icons](https://github.com/nervurejs/nervure/tree/main/packages/icons)** | Animated SVG icons drawn by hand, one colour or two, that draw themselves in and move on load, hover, click or in a loop | `npm install @nervure/icons` |
| **[ux-nervure](https://github.com/nervurejs/ux-nervure)** | Symfony UX bundle: a Twig component and a Stimulus controller | `composer require benmacha/ux-nervure` |
| **[laravel-nervure](https://github.com/nervurejs/laravel-nervure)** | Laravel package: a Blade component, Livewire ready | `composer require benmacha/laravel-nervure` |
| **[nervurejs.github.io](https://github.com/nervurejs/nervurejs.github.io)** | The website, built from the docs of nervure | |

Coming next in the family: selects (single and multiple) and a date and time picker, sharing the same themes.

## Start in one minute

```html
<div id="chart" style="height: 320px"></div>
<script src="https://cdn.jsdelivr.net/npm/nervure/cdn/nervure.min.js"></script>
<script>
  nervure.createChart(document.getElementById('chart'), {
    type: 'xy',
    categories: ['Jan', 'Feb', 'Mar', 'Apr'],
    series: [{ name: 'Sales', kind: 'bar', data: [12, 18, 15, 22] }],
  });
</script>
```

React, Vue, Svelte, Angular, Symfony and Laravel: [frameworks guide](https://nervurejs.github.io/guide/frameworks). For AI assistants: an MCP server and a skill, [nervure for assistants](https://nervurejs.github.io/ai/).

## Sponsors

nervure is free and stays free. These companies pay for the time it takes, and use it in their products.

<table>
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/Kerkonia"><img src="https://raw.githubusercontent.com/nervurejs/nervure/main/.github/sponsors/kerkonia.png" height="56" alt="Kerkonia"></a><br>
      <b><a href="https://github.com/Kerkonia">Kerkonia</a></b><br><sub>The company behind Pepprio and Pignelle</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://pepprio.com"><img src="https://raw.githubusercontent.com/nervurejs/nervure/main/.github/sponsors/pepprio.svg" height="56" alt="Pepprio"></a><br>
      <b><a href="https://pepprio.com">Pepprio</a></b><br><sub>Every delivery order on one tablet, for restaurants</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://pignelle.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nervurejs/nervure/main/.github/sponsors/pignelle-clair.svg"><img src="https://raw.githubusercontent.com/nervurejs/nervure/main/.github/sponsors/pignelle.svg" height="56" alt="Pignelle"></picture></a><br>
      <b><a href="https://pignelle.com">Pignelle</a></b><br><sub>Tools for real estate agencies</sub>
    </td>
  </tr>
</table>

To support nervure yourself: [GitHub Sponsors](https://github.com/sponsors/BenMacha).

## Maintainer

<a href="https://github.com/BenMacha"><img src="https://github.com/BenMacha.png?size=160" width="72" height="72" alt="Ali Ben Macha" align="left"></a>

**[Ali Ben Macha](https://github.com/BenMacha)**, IT and generative AI project manager, full-stack developer (Symfony, React). Contributor to Symfony, API Platform and Caddy. [benmacha.tn](https://benmacha.tn)

<br clear="left">

Issues, ideas and pull requests are welcome: start with [CONTRIBUTING.md](https://github.com/nervurejs/nervure/blob/main/CONTRIBUTING.md).
