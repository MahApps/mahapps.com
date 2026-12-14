Title: Win 10 (UWP)
Description: The look UWP drew on Windows 10, as a set to merge or as single styles
---

The Win10 styles draw a control the way UWP drew it on Windows 10: a filled accent square for a check box rather than an outline with a tick, a ring with a solid centre for a radio button, a rounded pill for the slider thumb, and a frame two pixels thick around a text box that turns accent-coloured once the caret is in it.

![The default styles and the Win10 ones](images/win10-controls.png)

Three of them are already what a control wears with nothing merged on your side: the [Slider](../styles/slider), the [RangeSlider](../controls/rangeslider) and the [WindowButtonCommands](../controls/windowbuttoncommands).

## The set

:::{.alert .alert-info}
**`Styles/Win10/Controls.xaml` is on `develop` and ships with the next release.** It is not in 2.4.11, where the styles below are individual keys you apply one control at a time.
:::

The set goes *in place of* `Styles/Controls.xaml` rather than next to it, because it merges that dictionary itself and puts its own styles in front of it:

```xml
<ResourceDictionary.MergedDictionaries>
    <ResourceDictionary Source="pack://application:,,,/MahApps.Metro;component/Styles/Win10/Controls.xaml" />
    <ResourceDictionary Source="pack://application:,,,/MahApps.Metro;component/Styles/Fonts.xaml" />
    <ResourceDictionary Source="pack://application:,,,/MahApps.Metro;component/Styles/Themes/Light.Blue.xaml" />
</ResourceDictionary.MergedDictionaries>
```

Everything the library has is still there. What comes out in the Windows 10 look is the `Button`, the `RepeatButton`, the `CheckBox`, the `RadioButton`, the `TextBox`, the `PasswordBox`, the `RichTextBox`, the `ComboBox`, the [box that holds several picks](../controls/multiselectioncombobox), the [suggestion box](../controls/autosuggestbox), the [shortcut box](../controls/hotkeybox), the [colour picker](../controls/colorpicker), the `ScrollBar`, the four [up-downs](../controls/numericupdown), the `Calendar`, the `DatePicker`, the [AnalogClock](../controls/analogclock), the two pickers, the [link](../styles/hyperlink), the [HyperlinkButton](../controls/hyperlinkbutton), the [ToolBar](../styles/toolbar), the [FlipView](../controls/flipview), the [PipsPager](../controls/pipspager), the [DataGrid](../styles/datagrid), the [TreeView](../styles/treeview), the [StatusBar](../styles/statusbar), the [GroupBox](../styles/groupbox) and the [Tile](../controls/tile); every other control keeps the default look, because the set has nothing of its own for it. The [tab strip](../styles/tabcontrol) of the set is the Pivot of UWP: large headers in SemiLight and a bar of the accent under the one showing.

Merge it into a window or a panel rather than into `App.xaml` and it reaches that part of the tree alone. The demo does exactly that, to stand the three sets next to each other.

Some styles are asked for by key rather than applied by type, and on `develop` the set answers those keys too, by handing its own style over under the plain key: `MahApps.Styles.Button.Accent`, the virtualised `ComboBox`, `ListBox`, `ListView` and `TreeView`, `MahApps.Styles.TextBox.Search`, `MahApps.Styles.PasswordBox.Revealed` (the box of the set, which has the eye already), the two animated `TabControl` variants, and the three item styles of the [box that holds several picks](../controls/multiselectioncombobox). Markup written for the default set, such as `Style="{DynamicResource MahApps.Styles.ListBox.Virtualized}"`, therefore comes out in the look of whichever set is merged above it, and the `.Win10` key is only needed to pick this look outside the set.

The controls of the set write in Segoe UI at 14, and the set brings a window style that does the same for plain text. A window derived from `MetroWindow` has to name that style itself; [Typography](../styles/typography) has the keys, the type ramp of the look and the window. The demo does exactly that, to stand the three sets next to each other.

The pickers of the set carry two habits its text box already had: the clear button is there only while the caret is in the field and something is written in it, and a picker that is switched off says so with the disabled colours rather than with a veil over it. [DatePicker](../styles/datepicker) has the detail. The combo box of the set takes the second of the two.

One thing about the set changes layout rather than looks. Its scrollbar is the two-state one a UWP window draws, a two-unit line until the pointer arrives, so the set also applies a scroll viewer that lays the bars *over* the content instead of beside it. Leave sixteen units of padding at the edge of anything interactive, or an expanded bar will cover it. [ScrollBars](../styles/scrollbars) has the whole story.

## The individual styles

Nothing forces the whole set on you. Every style in it has a key, and always has had one:

| Style | Covered on |
| --- | --- |
| `MahApps.Styles.Button.Win10`, `…Button.Accent.Win10` | [Buttons](../styles/buttons) |
| `MahApps.Styles.CheckBox.Win10` | [CheckBox](../styles/checkbox) |
| `MahApps.Styles.CheckBox.DataGrid.Win10` | [DataGrid columns](../styles/datagridcolumns) |
| `MahApps.Styles.RadioButton.Win10` | [RadioButton](../styles/radiobutton) |
| `MahApps.Styles.TextBox.Win10` (on `develop`) | [TextBox](../styles/textbox) |
| `MahApps.Styles.TextBox.Search.Win10` (on `develop`) | [TextBox](../styles/textbox) |
| `MahApps.Styles.PasswordBox.Win10` (on `develop`) | [PasswordBox](../styles/passwordbox) |
| `MahApps.Styles.RichTextBox.Win10` (on `develop`) | [TextBox](../styles/textbox) |
| `MahApps.Styles.ComboBox.Win10`, `…ComboBoxItem.Win10` (on `develop`) | [ComboBox](../styles/combobox) |
| `MahApps.Styles.AutoSuggestBox.Win10` (on `develop`) | [AutoSuggestBox](../controls/autosuggestbox) |
| `MahApps.Styles.MultiSelectionComboBox.Win10` (on `develop`) | [MultiSelectionComboBox](../controls/multiselectioncombobox) |
| `MahApps.Styles.HotKeyBox.Win10` (on `develop`) | [HotKeyBox](../controls/hotkeybox) |
| `MahApps.Styles.ColorPicker.Win10`, `…ColorCanvas.Win10`, `…ColorPalette.Win10`, `…ColorEyeDropper.Win10` (on `develop`) | [ColorPicker](../controls/colorpicker) |
| `MahApps.Styles.DatePicker.Win10` (on `develop`) | [DatePicker](../styles/datepicker) |
| `MahApps.Styles.ScrollBar.Win10`, `…ScrollViewer.Win10` (on `develop`) | [ScrollBars](../styles/scrollbars) |
| `MahApps.Styles.NumericUpDown.Win10` (on `develop`) | [NumericUpDown](../controls/numericupdown) |
| `MahApps.Styles.TabControl.Win10`, `…TabItem.Win10`, `…TabControl.Animated.Win10`, `…TabControl.AnimatedSingleRow.Win10` (on `develop`) | [TabControl](../styles/tabcontrol) |
| `MahApps.Styles.ToolTip.Win10` (on `develop`) | [ToolTip](../styles/tooltip) |
| `MahApps.Styles.ToolBar.Win10`, `…ToolBarTray.Win10` (on `develop`) | [ToolBar](../styles/toolbar) |
| `MahApps.Styles.FlipView.Win10` (on `develop`) | [FlipView](../controls/flipview) |
| `MahApps.Styles.PipsPager.Win10` (on `develop`) | [PipsPager](../controls/pipspager) |
| `MahApps.Styles.DataGrid.Win10` (on `develop`) | [DataGrid](../styles/datagrid) |
| `MahApps.Styles.TreeView.Win10`, `…TreeViewItem.Win10` (on `develop`) | [TreeView](../styles/treeview) |
| `MahApps.Styles.StatusBar.Win10`, `…StatusBarItem.Win10`, `…Separator.StatusBar.Win10` (on `develop`) | [StatusBar](../styles/statusbar) |
| `MahApps.Styles.GroupBox.Win10` (on `develop`) | [GroupBox](../styles/groupbox) |
| `MahApps.Styles.Tile.Win10` (on `develop`) | [Tile](../controls/tile) |
| `MahApps.Styles.Hyperlink.Win10` (on `develop`) | [Hyperlink](../styles/hyperlink) |
| `MahApps.Styles.HyperlinkButton.Win10` (on `develop`) | [HyperlinkButton](../controls/hyperlinkbutton) |
| `MahApps.Styles.Slider.Win10` | [Slider](../styles/slider) |
| `MahApps.Styles.RangeSlider.Win10` | [RangeSlider](../controls/rangeslider) |
| `MahApps.Styles.WindowButtonCommands.Win10` | [WindowButtonCommands](../controls/windowbuttoncommands) |

Each brings its own supporting pieces — `MahApps.Templates.Slider.Horizontal.Win10` and `.Vertical.Win10`, `MahApps.Styles.Thumb.Slider.Win10`, the two `RepeatButton.Slider.*Track.Win10` styles, the range slider's thumb and templates, and light and dark close-button styles for the window buttons.

To apply one everywhere without taking the set, declare an implicit style based on it:

```xml
<Style BasedOn="{StaticResource MahApps.Styles.CheckBox.Win10}" TargetType="{x:Type CheckBox}" />
```

`MahApps.Styles.CheckBox.DataGrid.Win10` is the one style the set leaves out, because a DataGrid column takes its style through `ElementStyle` and `EditingElementStyle` rather than by type.

:::{.alert .alert-info}
`MahApps.Styles.NumericUpDown.Win10` was called `MahApps.Styles.NumericUpDown.Fluent` up to and including 2.4.11. What it draws — a border that thickens when the control takes the caret, chevrons on the spin buttons, the text against the left edge — is this look and not the [WinUI](winui) one, so it is named for what it is. On `develop` it is the text box of this set with those two buttons standing in it, which is where its fill, its frame, its padding and its delete button come from, so an up-down and a text box next to each other in a form are the same height and the same colour.
:::

:::{.alert .alert-info}
The [Clean](clean) variant uses `MahApps.Styles.WindowButtonCommands.Clean.Win10` for its title-bar buttons, so if you are already on Clean you have the Win10 window buttons.
:::

## Additions from this site

The library stops at the controls above. For several others this documentation ships **drop-in dictionaries** in the same look, written for these pages and not part of the package:

| | |
| --- | --- |
| [`Controls.Calendar.Win10.xaml`](../../assets/xaml/Controls.Calendar.Win10.xaml) | a square calendar — see [Calendar](../styles/calendar) |
| [`Controls.DateTimePicker.Win10.xaml`](../../assets/xaml/Controls.DateTimePicker.Win10.xaml) | [DateTimePicker](../controls/datetimepicker) and [TimePicker](../controls/timepicker) |
| [`Controls.ScrollBar.Win10.xaml`](../../assets/xaml/Controls.ScrollBar.Win10.xaml) | [ScrollBars](../styles/scrollbars) |

On `develop` none of the three is needed any more: the calendar, the two pickers and the scroll bar all moved into the set itself, under the same keys, and the set applies them without anything being merged. In a released version all three are files.

Download them, merge them after the set, and read the page each one belongs to — several note what the built-in templates do and do not let a style reach.

## Related

[WinUI](winui) is the newer of the two looks, and its set stands on this one. [Clean](clean) and [Visual Studio](vs) are variants of a different kind: Clean restyles the window chrome, Visual Studio turns the whole application into a tool window.
