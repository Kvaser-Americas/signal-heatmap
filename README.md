# Signal Heatmap for Kvaser CanKing

**Kvaser Americas · Example extension · Version 1.1.3**

Monitor decoded CAN signals in a color-coded list or matrix. Signal Heatmap displays current values on a continuous blue → cyan → amber → red scale, with filtering, value sorting, and flexible layouts to help you scan multiple signals at once.

[![Download Signal Heatmap 1.1.3](assets/download-signal-heatmap.svg)](https://github.com/Kvaser-Americas/signal-heatmap/releases/download/v1.1.3/canking-signal-heatmap-1.1.3.tgz)

**Click the green button to download the extension.** Save `canking-signal-heatmap-1.1.3.tgz` and install it directly in CanKing using the steps below. You do not need to extract it, use Git, or install development tools.

> **Example software — provided as-is**
>
> This extension is provided **as-is, as an example**, without warranty or guaranteed technical support, updates, or bug fixes. You are responsible for evaluating, installing, configuring, testing, and maintaining it, and for determining whether it is suitable for your use. Review its licensing and limitations before use.

## Screenshot

![Signal Heatmap in Kvaser CanKing showing seven decoded signals in a matrix, with current numeric values and a shared blue-to-red color scale.](assets/signal-heatmap.png)

*Example matrix with All loaded signals enabled, alphabetical ordering, large tiles, automatic columns, and Visible values color scaling. Colors indicate relative values, not alarm states.*

## Requirements

- Kvaser CanKing 7 with extension installation and decoded DBC signal support.
- A DBC containing the signals you want to display, loaded in the measurement setup.
- The DBC database node connected to the applicable CAN source in CanKing.
- A running measurement with matching CAN traffic for live values.
- Appropriate Kvaser hardware and drivers when connecting to a physical CAN bus.

The screenshot shows CanKing 7.6.1. The included package documentation identifies CanKing API 7.5.1 as its development baseline and describes compatibility fixes for CanKing 7.5. A minimum supported CanKing version has not been independently verified here. Supply your own DBC for your measurement.

## Install

1. Click **Download Signal Heatmap** above and save the `.tgz` file.
2. Open **Kvaser CanKing**.
3. Open the **More (…)** menu and choose **Extensions → Install**.
4. Select `canking-signal-heatmap-1.1.3.tgz`.
5. Add or open the **Signal Heatmap** workspace view.
6. Load your DBC in the measurement setup and connect its database node to the applicable CAN source.
7. Start the measurement. The extension defaults to **All loaded signals**.

Keep the downloaded file in its original `.tgz` format. If the download button is unavailable, this version’s release attachment may not yet be published.

## Features

- **Multiple live signals:** Show signals from all loaded DBCs or choose a subset.
- **Continuous heat scale:** Low values appear blue, progressing through cyan and amber to red for high values.
- **Sorting:** Order by signal name, numeric value low-to-high, or numeric value high-to-low.
- **Filtering:** Find signals by signal, database, message, or source name.
- **List or matrix:** Choose a one-column list or responsive matrix with automatic or fixed column counts.
- **Tile sizing:** Choose small, medium, or large heights.
- **Color-range options:** Use signal-specific DBC limits or scale colors relative to the visible values.
- **Range fallback:** Infer the representable range for integer signals when DBC limits are unusable, such as `[0|0]`.
- **Project settings:** Save signal selection, list mode, sorting, and color-range mode in the CanKing project.
- **Controlled refresh:** Update the display at up to 10 Hz while retaining the newest received value.

## Quick start

1. Leave **All loaded signals** enabled to see the available signals, or disable it to select a subset.
2. Enter a name in **Filter signals** to narrow the display.
3. Use **Order** to sort alphabetically or by value.
4. Choose **List** or **Matrix** under **Layout**.
5. Set the tile **Height** and, for a matrix, choose automatic or fixed **Columns**. Fixed column counts act as a maximum; the layout reduces columns when the pane is too narrow.
6. Select the appropriate **Color range** for your task.

## Understanding the colors

**DBC range** uses each signal’s own valid DBC minimum and maximum. If an integer signal has unusable limits, the extension infers its representable physical range using its signal definition. This can produce a broad scale, so small live changes may have little visible effect.

**Visible values** scales colors relative to the values currently visible on screen. It can help when DBC limits are absent or unhelpful, but large-magnitude signals can dominate the scale. Filtering or selecting a different subset can change the colors even when a particular signal’s value has not changed.

Signals may have different units and ranges. Color alone does not establish comparable physical meaning, severity, or an alarm condition. Read the numeric values and scale alongside the colors.

## Troubleshooting and limitations

**No signals or values:** Confirm the DBC is loaded, its database node is connected to the correct CAN source, and the measurement is receiving matching traffic. The visible, live, and subscribed counts provide context about the displayed signals.

**Most tiles have similar colors:** Check the range mode. In Visible values mode, one much larger signal can dominate the scale. In DBC range mode, a broad declared or inferred range can make small changes difficult to see.

**Display appears slower than incoming traffic:** Display refreshes are capped at 10 Hz. This is a current-value display, not a view of every individual signal update.

**An error appears:** Use the visible retry control if offered. Include the circumstances and CanKing version when reporting the problem.

Validate your DBC, source connections, and displayed values for your application. This is example software for self-service use.

## Version 1.1.3

The included documentation describes a fix for a CanKing 7.5 historical-frame timestamp issue that could blank the heatmap when a Signal Plot was open beside it. This version uses a compatibility-safe decoded-frame collector and normalized timestamps.

Earlier updates added list/matrix layouts, tile heights, visible/live/subscribed counts, improved workspace resizing and online/offline handling, and a visible error-retry control.

## Feedback and product support

Where enabled, use this repository’s **Issues** tab to report problems or suggest improvements. Include your CanKing version, extension version, layout/range settings, and steps to reproduce the problem. A response or fix is not guaranteed. Do not include confidential databases, traffic, or customer data in public reports.

For general Kvaser product information, downloads, and support resources, visit [kvaser.com](https://kvaser.com). This does not imply support for this example extension.

## Distribution and licensing

This repository distributes a built CanKing extension package. The supplied package is marked `UNLICENSED` and does not include an open-source license or the original development source project. Public download availability does not itself grant an open-source license. No additional license permissions are granted by this README.

---

**Kvaser Americas** · [Kvaser website](https://kvaser.com) · [Kvaser Americas on GitHub](https://github.com/Kvaser-Americas)
