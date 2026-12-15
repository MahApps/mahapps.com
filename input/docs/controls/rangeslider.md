Title: RangeSlider
Description: A slider with a lower and an upper value
---

`RangeSlider` picks a range rather than a value. It has three thumbs — one at each end and one for the band between them — and derives from `RangeBase`, so `Minimum`, `Maximum`, `SmallChange` and `LargeChange` are the familiar ones. The range itself is `LowerValue` and `UpperValue`.

![The Win10 and default RangeSlider styles](images/rangeslider-styles.png)

```xml
<mah:RangeSlider Width="190"
                 Minimum="0"
                 Maximum="100"
                 LowerValue="30"
                 UpperValue="70" />
```

:::{.alert .alert-warning}
Set `Minimum` and `Maximum`. Unlike the [Slider](../styles/slider) styles, neither `RangeSlider` style sets them, so they come straight from `RangeBase` as **0 and 1** — a range slider without them clamps everything you give it to 1.
:::

## The two styles

| Style | |
| --- | --- |
| `MahApps.Styles.RangeSlider.Win10` | **the implicit one** — a 2px track and tall rounded thumbs |
| `MahApps.Styles.RangeSlider` | a thicker track and small grey thumbs |

Both live in `Themes/RangeSlider.xaml` and the implicit one is applied through `Generic.xaml`, so neither needs a dictionary merged. As with the plain slider, the Win10 style additionally sets `IsMoveToPointEnabled="True"`.

```xml
<mah:RangeSlider Style="{DynamicResource MahApps.Styles.RangeSlider}" />
```

## MinRange and MinRangeWidth

These two sound alike and are not:

| | | |
| --- | --- | --- |
| `MinRange` | in value units | how close `LowerValue` and `UpperValue` may get. Default `0` |
| `MinRangeWidth` | in pixels | obsolete and without effect. In 2.4.11 the minimum width of the middle thumb, default `30` |

An empty range is drawn as nothing: the two thumbs meet, and either of them opens the range again when it is pulled the way it can go. A thumb hangs over the end of the track by half its width, so its middle is the point its value stands for and a click with `IsMoveToPointEnabled` lands on the value under the mouse. A range of `MinRange` is the same width wherever it stands on the track.

:::{.alert .alert-warning}
**`MinRangeWidth` does nothing in 3.0.** It is marked obsolete, so a build that sets it still runs and warns rather than failing, and it will be removed. Drop the attribute; nothing takes its place. What it bought — thirty pixels of band to grab where the two values sit on the same spot — was paid for with every thumb on the control standing off its tick.
:::

In 2.4.11 `MinRangeWidth` is a floor on the *drawn* band, not on the values:

![The two thumbs at the same value, with and without MinRangeWidth](images/rangeslider-minrangewidth.png)

Both panels have `LowerValue` and `UpperValue` at 50. On the left, the default `MinRangeWidth` of 30 keeps thirty pixels of filled track between the thumbs anyway; only `MinRangeWidth="0"` lets them meet.

```xml
<mah:RangeSlider Minimum="0" Maximum="100"
                 LowerValue="50" UpperValue="50"
                 MinRangeWidth="0" />
```

It is also coerced to at most half the track length, and it is taken off the track before the values are laid out on it, so both thumbs stand off the tick their value belongs to ([#4392](https://github.com/MahApps/MahApps.Metro/issues/4392), [#4113](https://github.com/MahApps/MahApps.Metro/issues/4113)).

`MinRange` coerces the values rather than assigning them, and a later `Minimum` or `Maximum` asks all three of them again, so the order the attributes are written in does not matter.

:::{.alert .alert-warning}
In 2.4.11, write `MinRange` **after** `Minimum`, `Maximum` and the two values, and after a `Style` that carries them. Written first, it is measured against the 0 and 1 a `RangeSlider` starts out with and pins `UpperValue` down to fit as a local value, so `<mah:RangeSlider MinRange="20" Style="{StaticResource TheRange}" />` comes up at 0 to 20. XamlStyler sorts `MinRange` in front of `Style` by itself.
:::

## Colours

Both styles take their brushes from [SliderHelper](../helper/sliderhelper), the same twelve as the plain slider — thumb, track and filled track, each with a hover, pressed and disabled variant. The middle thumb is painted from the `TrackValue` set.

![The default colours, a green set, and the disabled state](images/rangeslider-brushes.png)

```xml
<mah:RangeSlider Minimum="0" Maximum="100" LowerValue="30" UpperValue="70"
                 mah:SliderHelper.ThumbFillBrush="#FF1B5E20"
                 mah:SliderHelper.TrackValueFillBrush="#FF43A047"
                 mah:SliderHelper.TrackFillBrush="#FFC8E6C9" />
```

Set the `Hover` and `Pressed` variants too, or the slider goes back to the theme colour as soon as the pointer is over it.

`Foreground` is the tick colour here, not the track colour.

## Ticks and the selection range

![No ticks, ticks on both sides, and a selection range](images/rangeslider-ticks.png)

```xml
<mah:RangeSlider Minimum="0" Maximum="100" LowerValue="30" UpperValue="70"
                 TickFrequency="10"
                 TickPlacement="Both" />
```

`TickFrequency`, `Ticks`, `TickPlacement` and `IsSnapToTickEnabled` behave as they do on a `Slider`. `IsSnapToTickEnabled` makes both thumbs land on ticks.

`IsSelectionRangeEnabled` together with `SelectionStart` and `SelectionEnd` marks a sub-range — the grey wedges in the third panel. Those markers are drawn **on the tick bars**, so they are invisible unless `TickPlacement` is also set.

## Interaction

| Property | Default | |
| --- | --- | --- |
| `IsMoveToPointEnabled` | `False`, but `True` in the Win10 style | clicking the track jumps the nearest thumb there instead of stepping |
| `Interval` | `100` | milliseconds between steps while the button is held, when `IsMoveToPointEnabled` is off |
| `MoveWholeRange` | `False` | a click outside the range moves the whole band instead of just the near thumb |
| `ExtendedMode` | `False` | see below |
| `AutoToolTipPlacement` | `None` | `TopLeft` or `BottomRight` to show the value while dragging |
| `AutoToolTipPrecision` | `0` | decimal places in that tooltip |

A thumb being dragged stops at the other value instead of pushing it along, so the value nobody is holding stays where it was put. A click with `IsSnapToTickEnabled` takes the tick nearest to where it landed, so half way between two ticks is where the answer changes.

:::{.alert .alert-info}
**Both changed in 3.0.** In 2.4.11 a drag is handed over to the other thumb once the two meet, and a click takes the next tick past it in the direction of travel, a whole interval away from what was pointed at when it lands a hair short of a tick.
:::

Without `ExtendedMode`, clicking inside the range only drags the band. With it on, **Ctrl + left click** inside the range moves the lower thumb and **Ctrl + right click** moves the upper one, so both ends stay reachable without leaving the band.

The middle mouse button toggles `MoveWholeRange` — undocumented in the library, but it is there.

## Vertical

![Both styles turned vertical](images/rangeslider-vertical.png)

```xml
<mah:RangeSlider Height="110"
                 Orientation="Vertical"
                 Minimum="0" Maximum="100"
                 LowerValue="30" UpperValue="70" />
```

Each style carries a second template and swaps to it on `Orientation="Vertical"` through a trigger. That trigger beats a `Template` setter in a style derived from it — see the warning under [Slider](../styles/slider#vertical), which applies here word for word.

## The drag tooltip

`AutoToolTipPlacement` shows the value being dragged. Three templates shape it: `AutoToolTipLowerValueTemplate` and `AutoToolTipUpperValueTemplate` for the end thumbs, and `AutoToolTipRangeValuesTemplate` for the middle one, whose data context is a `RangeSliderAutoTooltipValues` carrying both values.

```xml
<mah:RangeSlider Width="190"
                 Minimum="0" Maximum="100"
                 LowerValue="30" UpperValue="70"
                 AutoToolTipPlacement="TopLeft"
                 AutoToolTipPrecision="2">
    <mah:RangeSlider.AutoToolTipRangeValuesTemplate>
        <DataTemplate DataType="mah:RangeSliderAutoTooltipValues">
            <UniformGrid Columns="2" Rows="2">
                <TextBlock HorizontalAlignment="Right" Text="From:" />
                <TextBlock HorizontalAlignment="Right" Text="{Binding LowerValue, StringFormat='{}{0:N2}'}" />
                <TextBlock HorizontalAlignment="Right" Text="To:" />
                <TextBlock HorizontalAlignment="Right" Text="{Binding UpperValue, StringFormat='{}{0:N2}'}" />
            </UniformGrid>
        </DataTemplate>
    </mah:RangeSlider.AutoToolTipRangeValuesTemplate>
</mah:RangeSlider>
```

## Events

`LowerValueChanged` and `UpperValueChanged` fire for the individual ends, `RangeSelectionChanged` for the range as a whole. Each of the three thumbs also raises its own `DragStarted`, `DragDelta` and `DragCompleted` — `LowerThumbDragStarted`, `CentralThumbDragDelta`, `UpperThumbDragCompleted` and so on — which is what to hang expensive work off, rather than recomputing on every value change while a thumb is moving.

## Mouse wheel

[SliderHelper](../helper/sliderhelper) applies here as well:

```xml
<mah:RangeSlider mah:SliderHelper.EnableMouseWheel="MouseHover"
                 mah:SliderHelper.ChangeValueBy="LargeChange"
                 SmallChange="1"
                 LargeChange="10" />
```

## Keyboard

A range slider has two values, so a key has to be told which one it means: the thumb that was last touched is the one the keyboard talks to. Click a thumb, or tab onto the control, and the keys move that value.

| | |
| --- | --- |
| Left and right, up and down on an upright slider | by `SmallChange` |
| Page up and page down | by `LargeChange` |
| Home and End | to `Minimum` or `Maximum`, as far as the other value allows |

`MinRange` holds against the keyboard as well, and a thumb pressed against the other one stops there instead of pushing it along. A ring around the thumb says which one has the keyboard. Tabbing onto the control hands the keys to the lower thumb.

:::{.alert .alert-info}
**New in 3.0.** In 2.4.11 a `RangeSlider` does nothing at all when a key is pressed.
:::

## Driving one from a test

A range slider holds two values, and no automation pattern holds two. What a client is handed is the control for the range and one of the outer thumbs for each end of it:

| | |
| --- | --- |
| the control | a slider, reading out both ends at once as its item status |
| `PART_LeftThumb` | the lower value, to read and to set |
| `PART_RightThumb` | the upper value, the same way |
| `PART_MiddleThumb` | moves the whole range, so it carries no value |

Setting one end through a client goes through the same rules as dragging it: `MinRange` holds, and neither end passes the other.

:::{.alert .alert-info}
**New in 3.0**, which is [#4454](https://github.com/MahApps/MahApps.Metro/issues/4454). In 2.4.11 the control is not in the automation tree at all, only the three thumbs of its template are, so a tool can drag a handle but cannot read a value or set one.
:::

## Origin

The control came from the Avalon Controls Library (MS-PL) by way of [this fork](https://github.com/jogibear9988/avaloncontrolslib); the original CodePlex site is gone. It has been rewritten considerably since.
