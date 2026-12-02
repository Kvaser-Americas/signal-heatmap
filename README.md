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

## Version 1.1.3

The included documentation describes a fix for a CanKing 7.5 historical-frame timestamp issue that could blank the heatmap when a Signal Plot was open beside it. This version uses a compatibility-safe decoded-frame collector and normalized timestamps.

Earlier updates added list/matrix layouts, tile heights, visible/live/subscribed counts, improved workspace resizing and online/offline handling, and a visible error-retry control.

---

**Kvaser Americas** · [Kvaser website](https://kvaser.com) · [Kvaser Americas on GitHub](https://github.com/Kvaser-Americas)
