# Minecraft Aurora

A dark [T3 Code](https://github.com/pingdotgg/t3code) theme with a dithered Minecraft night scene behind the app: snowy mountains, a lake and a green aurora in a pink and purple sky. Buttons and gauges are purple and pink to match.

![The theme background: a pixelated Minecraft lake at night under a green aurora](themes/minecraft-aurora.png)

It is based on [Cloudbreaker](https://github.com/Haaris-7/Cloudbreaker) by Haaris-7.

## Install

The theme is two files. Both go in T3 Code's themes folder, on the machine that runs the T3 Code server.

macOS, Linux or WSL:

```sh
git clone https://github.com/gusquadri/minecraft-aurora-t3-theme.git
mkdir -p ~/.t3/userdata/themes
cp minecraft-aurora-t3-theme/themes/minecraft-aurora.* ~/.t3/userdata/themes/
```

Windows PowerShell:

```powershell
git clone https://github.com/gusquadri/minecraft-aurora-t3-theme.git
New-Item -ItemType Directory -Force "$HOME\.t3\userdata\themes" | Out-Null
Copy-Item minecraft-aurora-t3-theme\themes\minecraft-aurora.* "$HOME\.t3\userdata\themes\"
```

Then pick **Minecraft Aurora** in **Settings → Appearance**. Keep the two file names the same, because T3 Code finds the background by the theme's file name.

## Panels

The theme also restyles two panels in the thread details card:

- **Machine load:** CPU, memory and disk as ring gauges
- **Usage limits:** session and weekly limits as bars with a pace marker, amber when close and red when over

T3 Code hides both by default. To show them, right-click the thread details card and tick their names.

## Changes from Cloudbreaker

- A new background, dithered to 768×480 with 16 colors and scaled up 5×
- Purple and pink accents in place of blue-gray
- A lighter shade over the background: 45%, where Cloudbreaker Evening uses 55%
- The context window panel keeps T3 Code's own look

## Palette

| Role | Color |
| --- | --- |
| Accent | `#86499a` |
| Button gradient | `#2c1840` → `#86499a` → `#b56bb0` |
| Gauge gradient | `#b56bb0` → `#f2b3d6` |
| Focus ring | `#b56bb0` |
| Panels | `#0c0e0f` |
| Text | `#f5f5f5` |

## Known limits

The CSS overrides some of T3 Code's own classes, so a T3 Code update that renames them can break parts of the theme. T3 Code's mobile app doesn't use themes.

## License

The theme is [MIT](LICENSE) licensed, and the license file keeps Cloudbreaker's copyright notice. The background is an edited version of a separate wallpaper and doesn't come from Cloudbreaker.

This is a fan-made theme. It is not an official Minecraft product, and it is not approved by or associated with Mojang or Microsoft.
