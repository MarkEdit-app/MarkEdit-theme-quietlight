# MarkEdit-theme-quietlight

[Quiet Light](https://uiwjs.github.io/react-codemirror/#/theme/data/quietlight) for [MarkEdit](https://github.com/MarkEdit-app/MarkEdit).

- [CSS theme](dist/markedit-theme-quietlight.css) for **MarkEdit v1.38.0+**, selectable alongside built-in themes and preserving font family, size, and spacing settings.
- [Legacy JavaScript theme](dist/markedit-theme-quietlight.js), retained for compatibility with older builds and using [MarkEdit-theming](https://github.com/MarkEdit-app/MarkEdit-theming).

<img width="344" title="Quiet Light" src="https://github.com/user-attachments/assets/872f8d5c-30c3-4726-9801-90ad9e75508c" /><br>

For CSS customization, see MarkEdit's [Theming guide](https://github.com/MarkEdit-app/MarkEdit/wiki/Theming). Keep personal overrides in `editor.css` instead of modifying the installed theme.

## Installation

Install from the [MarkEdit Extension Registry](https://markedit-app.github.io/extensions/#markedit-theme-quietlight).

Fresh CSS installations select Quiet Light as your Light Theme without restarting. When updating an enabled JavaScript installation to CSS, relaunch once to select its replacement automatically. Legacy theme-specific customizations are not transferred.

## Settings

The CSS theme works like a built-in theme: choose it in **Settings**. Quiet Light provides one light palette, which you can select for either appearance. Switching CSS themes does not require restarting.

The following configuration applies **only to the legacy JavaScript build**, which applies in light mode only. In [settings.json](https://github.com/MarkEdit-app/MarkEdit/wiki/Customization#advanced-settings), its defaults are:

```json
{
  "extension.markeditThemeQuietLight": {
    "enabledMode": "both"
  }
}
```

- `enabledMode`: Enabled color scheme (`both` or `light` enables this light-only theme; `dark` or `none` disables it).

For legacy color overrides, see the [MarkEdit-theming customization guide](https://github.com/MarkEdit-app/MarkEdit-theming/wiki#customization).

## Development

The [CSS stylesheet](dist/markedit-theme-quietlight.css) is authored directly and needs no build step.

`yarn install && yarn build` rebuilds the **legacy JavaScript** locally in `dist`, preserving the CSS file. It does not install or copy either build into MarkEdit.

## Credits

The palette and syntax colors are adapted from [@uiw/codemirror-theme-quietlight](https://github.com/uiwjs/react-codemirror) v4.24.1. Editor controls use the palette adapted to MarkEdit. Attribution and the MIT license are included in the stylesheet.
