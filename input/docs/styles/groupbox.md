Title: GroupBox
Description: The GroupBox styles
---

A `GroupBox` gets an accent-filled header band and a bordered body. There are two alternative styles, a Windows 10 and a WinUI one on `develop`, and the header is reachable through attached properties rather than a template.

![The three GroupBox styles](images/groupbox-styles.png)

## The implicit style

`Styles/Controls.xaml` applies `MahApps.Styles.GroupBox` to every `GroupBox`. Merging that dictionary — which the [quick start](../guides/quick-start) does — is all it takes:

```xml
<ResourceDictionary Source="pack://application:,,,/MahApps.Metro;component/Styles/Controls.xaml" />
```

## The three styles

| Style | Lives in | |
| --- | --- | --- |
| `MahApps.Styles.GroupBox` | `Controls.xaml` | the implicit one: accent header band, bordered body |
| `MahApps.Styles.GroupBox.Clean` | `Styles/Clean/Controls.xaml` | no band; the header is plain text, and a hairline runs down either side of the body |
| `MahApps.Styles.GroupBox.VisualStudio` | `Styles/VS/Controls.xaml` | the Visual Studio tool-window look |
| `MahApps.Styles.GroupBox.Win10` | `Controls.xaml` | the header as plain text above a frame of one unit (on `develop`) |
| `MahApps.Styles.GroupBox.WinUI` | `Controls.xaml` | the header above a card (on `develop`) |

:::{.alert .alert-warning}
The last two are **not** merged by `Controls.xaml`. Add the dictionary they live in before using them, or the `Style` reference resolves to nothing. The Visual Studio one also needs `Styles/VS/Colors.xaml`, and it is drawn for the dark Visual Studio theme — on a light background its header all but disappears, which is why the figure above puts it on a dark backdrop.
:::

```xml
<GroupBox Header="Details" Style="{DynamicResource MahApps.Styles.GroupBox.Clean}">
    <GroupBox.Resources>
        <ResourceDictionary Source="pack://application:,,,/MahApps.Metro;component/Styles/Clean/Controls.xaml" />
    </GroupBox.Resources>
    <TextBlock Text="some content" />
</GroupBox>
```

```xml
<GroupBox Header="Details" Style="{DynamicResource MahApps.Styles.GroupBox.VisualStudio}">
    <GroupBox.Resources>
        <ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>
                <ResourceDictionary Source="pack://application:,,,/MahApps.Metro;component/Styles/VS/Controls.xaml" />
                <ResourceDictionary Source="pack://application:,,,/MahApps.Metro;component/Styles/VS/Colors.xaml" />
            </ResourceDictionary.MergedDictionaries>
        </ResourceDictionary>
    </GroupBox.Resources>
    <TextBlock Text="some content" />
</GroupBox>
```

Merging the dictionary once in `App.xaml` is tidier than per control; it is shown here on the control only to keep the sample self-contained.

## The Windows 10 and the WinUI look

:::{.alert .alert-info}
**Both are on `develop`.** They are not in 2.4.11.
:::

Neither UWP nor WinUI has a group box, so the two are drawn after a section of the Windows settings: the header as text above, with no band behind it, and what belongs to it in a frame of its own below. The [Win10](../stylevariants/win10) and the [WinUI](../stylevariants/winui) set apply them by type, and both live in `Controls.xaml`, so they can be named on a single group box without merging anything:

```xml
<GroupBox Header="Notifications" Style="{StaticResource MahApps.Styles.GroupBox.WinUI}">
    <CheckBox Content="Show banners" />
</GroupBox>
```

`MahApps.Styles.GroupBox.Win10` writes the header in SemiBold Segoe UI and puts the content in a square frame of one unit in the quiet line colour of that set, with 12 of padding and no fill. `MahApps.Styles.GroupBox.WinUI` is the header in the BodyStrong cut of Segoe UI Variable over a card: the card fill, the card line round it, the corners of `MahApps.CornerRadius.WinUI.Control` and 16 of padding.

Both share the template `MahApps.Templates.GroupBox.Windows`. It reads the same `HeaderedControlHelper` properties as the Metro one and draws the frame from `Background`, `BorderBrush`, `BorderThickness` and `ControlsHelper.CornerRadius`, so all of it can be set on the control. Both write the header as it was typed rather than in capitals.

## Header casing

The Metro style sets `ControlsHelper.ContentCharacterCasing` to `Upper`, so a header reads as capitals whatever you typed. Set it back to have the text as written:

![Upper, Normal and Lower header casing](images/groupbox-casing.png)

```xml
<GroupBox Header="Details" mah:ControlsHelper.ContentCharacterCasing="Normal" />
```

## Restyling the header

The header's colours, font and padding come from `HeaderedControlHelper`, so they can be changed without replacing the template:

![The default header and a recoloured one](images/groupbox-header.png)

```xml
<GroupBox Header="Details"
          mah:HeaderedControlHelper.HeaderBackground="{DynamicResource MahApps.Brushes.Accent}"
          mah:HeaderedControlHelper.HeaderForeground="{DynamicResource MahApps.Brushes.IdealForeground}"
          mah:HeaderedControlHelper.HeaderFontSize="16"
          mah:HeaderedControlHelper.HeaderMargin="10 6" />
```

The style sets three of these itself: `HeaderBackground` to the accent brush, `HeaderFontSize` to the content size, and `HeaderForeground` deliberately to `{x:Null}` so the template can pick a foreground that reads against the band. The full list is on the [HeaderedControlHelper](../helper/headeredcontrolhelper) page.

## Related

[Expander](expander) is the same header on a control that folds away, and uses the same helper.
