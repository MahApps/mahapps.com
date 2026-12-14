Title: StatusBar
Description: The StatusBar and StatusBarItem styles
---

Two implicit styles, applied by `Styles/Controls.xaml`. A MahApps status bar is not a grey strip at the bottom of the window — it is a second title bar, in the accent colour, and it dims with the window.

![A status bar in an active MetroWindow](images/statusbar-default.png)

```xml
<mah:MetroWindow>
    <DockPanel>
        <StatusBar DockPanel.Dock="Bottom">
            <StatusBarItem Content="Ready" />
            <Separator Style="{StaticResource MahApps.Styles.Separator.StatusBar}" />
            <StatusBarItem Content="Ln 42, Col 7" />
            <Separator Style="{StaticResource MahApps.Styles.Separator.StatusBar}" />
            <StatusBarItem Content="UTF-8" />
        </StatusBar>
        <!-- content -->
    </DockPanel>
</mah:MetroWindow>
```

| Style | |
| --- | --- |
| `MahApps.Styles.StatusBar` | the implicit one |
| `MahApps.Styles.StatusBarItem` | the implicit item style |
| `MahApps.Styles.Separator.StatusBar` | the separator between items — **keyed, see below** |
| `MahApps.Styles.StatusBar.Clean` | the Clean variant, dark text instead of light |
| `MahApps.Styles.StatusBar.Win10`, `MahApps.Styles.StatusBarItem.Win10`, `MahApps.Styles.Separator.StatusBar.Win10` | the Windows 10 look (on `develop`) |
| `MahApps.Styles.StatusBar.WinUI`, `MahApps.Styles.StatusBarItem.WinUI`, `MahApps.Styles.Separator.StatusBar.WinUI` | the WinUI look (on `develop`) |

## It borrows the window title colour

The style has no `Background` setter. Two `MultiDataTrigger`s supply one by reaching up to the `MetroWindow`:

| Window | Background |
| --- | --- |
| active | the window's `WindowTitleBrush` |
| not active | its `NonActiveWindowTitleBrush` |

So the bar matches the title bar, accent and all, and greys out with it when the window loses focus. That is also why `Foreground` is `MahApps.Brushes.IdealForeground` — the colour picked to read against the accent — and why the separator and the item border use it too.

:::{.alert .alert-warning}
**Outside a `MetroWindow` the bar disappears.** The two triggers bind through `FindAncestor` to a `MetroWindow`; with none above it they supply nothing, the background stays unset, and light text is left on the page:

![The same bar with and without a MetroWindow above it](images/statusbar-nowindow.png)

Both panels are the same markup. If you need a status bar in a plain `Window`, in a dialog, or anywhere else outside the window chrome, set `Background` and `Foreground` yourself:

```xml
<StatusBar Background="{DynamicResource MahApps.Brushes.Accent}"
           Foreground="{DynamicResource MahApps.Brushes.IdealForeground}" />
```
:::

## The separator is not applied for you

![A bare separator and a styled one](images/statusbar-separator.png)

:::{.alert .alert-info}
**On `develop` the separator is applied for you.** `Styles/Controls.xaml` puts `MahApps.Styles.Separator.StatusBar` under `StatusBar.SeparatorStyleKey`, and the Win10 and the WinUI set put their own separators there, so a plain `<Separator/>` in a bar comes out right. What follows is for 2.4.11.
:::

A `<Separator/>` inside a `StatusBar` takes its style from `StatusBar.SeparatorStyleKey`, and **MahApps does not define that key**. The bar therefore gets the separator the system theme supplies, which is inset from the top and bottom of the strip and drawn for a grey one rather than for an accent-coloured one. The MahApps separator is `IdealForeground` at 0.75 opacity over the whole height of the bar, which is what belongs there.

`MahApps.Styles.Separator.StatusBar` exists; it just has to be asked for, on every separator:

```xml
<Separator Style="{StaticResource MahApps.Styles.Separator.StatusBar}" />
```

:::{.alert .alert-warning}
**An implicit style will not do it for all of them.** While it prepares the containers, a `StatusBar` hands every separator a resource reference to `SeparatorStyleKey`, and that beats an implicit `TargetType="{x:Type Separator}"` style, so one put in the bar's resources without a key changes nothing. Under the key it does, and then the one line really is all of them:

```xml
<StatusBar.Resources>
    <Style x:Key="{x:Static StatusBar.SeparatorStyleKey}"
           BasedOn="{StaticResource MahApps.Styles.Separator.StatusBar}"
           TargetType="{x:Type Separator}" />
</StatusBar.Resources>
```

The same style under the same key in `App.xaml` covers every status bar in the application. Naming the style on the separator itself keeps working either way, since a style set there is a local value and the bar leaves that alone.
:::

## Fonts

Like [menus](menus), the status bar takes its font family, style and weight from the Windows shell settings rather than from `Fonts.xaml`:

```xml
<Setter Property="FontFamily" Value="{DynamicResource {x:Static SystemFonts.StatusFontFamilyKey}}" />
```

Only the size is the library's, `MahApps.Font.Size.StatusBar`, which is 12. MahApps redefines the system *colour* keys in its themes but not the system *font* keys, so this really is the user's status-bar font.

## Items

`MahApps.Styles.StatusBarItem` is short: `Padding` of 3, content left-aligned and vertically centred, a `BorderBrush` of `IdealForeground` with no thickness, and a disabled foreground of `Gray2`.

A `StatusBarItem` is a `ContentControl`, so anything goes in it — a [ProgressBar](progressbar) for a background job is the usual second inhabitant of a status bar:

```xml
<StatusBarItem>
    <ProgressBar Width="120" Height="10" IsIndeterminate="True" />
</StatusBarItem>
```

## Something at the right end

A status bar arranges its items in a `DockPanel`, so `DockPanel.Dock="Right"` is what moves one to the other side. That alone does not do it: the panel a status bar brings has `LastChildFill` on, the last item therefore takes everything that is left over, and its content stays where it started. Hand the bar a panel of its own and the docking works:

```xml
<StatusBar>
    <StatusBar.ItemsPanel>
        <ItemsPanelTemplate>
            <DockPanel LastChildFill="False" />
        </ItemsPanelTemplate>
    </StatusBar.ItemsPanel>
    <StatusBarItem Content="Ready" />
    <StatusBarItem DockPanel.Dock="Right" Content="Ln 42, Col 7" />
</StatusBar>
```

That is WPF's doing rather than the library's: a status bar with no style at all behaves the same way.

## The Windows 10 and the WinUI look

:::{.alert .alert-info}
**Both are on `develop`.** They are not in 2.4.11.
:::

Neither UWP nor WinUI has a status bar, so the two looks are drawn after the strip at the bottom of Notepad and the Explorer: a neutral band with a line along its top, text at the size of a caption, and thin dividers between the items. The [Win10](../stylevariants/win10) and the [WinUI](../stylevariants/winui) set apply them by type, the separator included.

```xml
<StatusBar Style="{StaticResource MahApps.Styles.StatusBar.WinUI}">
    <StatusBarItem Content="Ready" Style="{StaticResource MahApps.Styles.StatusBarItem.WinUI}" />
    <Separator Style="{StaticResource MahApps.Styles.Separator.StatusBar.WinUI}" />
    <StatusBarItem Content="Ln 42, Col 7" Style="{StaticResource MahApps.Styles.StatusBarItem.WinUI}" />
</StatusBar>
```

| | Windows 10 | WinUI |
| --- | --- | --- |
| Band | the chrome colour of the theme, a line of `SystemControlForegroundBaseLow` along the top | the fill a layer on Mica takes, a divider line along the top |
| Text | Segoe UI at the caption size, in the full text colour | the caption cut of Segoe UI Variable, in the secondary text colour |
| Item | `Padding` of 8 by 4 | `Padding` of 12 by 4 |
| Separator | one unit, six units in from the top and the bottom | the same, in the divider colour |

Unlike the Metro bar these do not borrow the title brush of the window, so they look the same in a `MetroWindow`, in a plain `Window` and in a dialog, and the strip stays quiet whatever accent the window has. The fonts are the ones of the set rather than the status-bar font of the shell.

## The Clean variant

`Styles/Clean/StatusBar.xaml` holds `MahApps.Styles.StatusBar.Clean` and `MahApps.Styles.Separator.Clean`. Each is the ordinary style with one setter changed — the foreground and the separator colour move from `IdealForeground` to `MahApps.Brushes.ThemeForeground`, so the text is dark rather than light.

:::{.alert .alert-warning}
The dictionary is not merged by `Controls.xaml`; add `Styles/Clean/StatusBar.xaml` first. And note that the variant does **not** change the background — the window-title triggers are inherited along with everything else, so on a dark accent you would be putting dark text on it. It is meant for the Clean style set, where the title brush is light.
:::

```xml
<StatusBar Style="{DynamicResource MahApps.Styles.StatusBar.Clean}" />
```
