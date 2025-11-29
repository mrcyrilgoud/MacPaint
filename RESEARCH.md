# Mac Paint Alternatives Research

This document summarizes findings for open-source or free Mac applications that offer an MS Paint-like experience, focusing on simple clean UIs, broad file format support, and stability.

## Top Recommendations

### 1. Paintbrush
*   **Description**: "The original simple paint program for macOS". It is explicitly designed to be the Mac equivalent of MS Paint.
*   **License**: Open Source (GPL v3).
*   **Status**: Maintenance mode (Last major updates around 2021, but still works).
*   **UI**: Extremely simple, clean, and native Cocoa interface. "Eerily familiar" to MS Paint.
*   **File Support**: BMP, PNG, JPEG, TIFF, GIF.
*   **Stability**: Generally good for basic tasks. Some historical user reports of minor bugs (resizing/pasting) but remains the most direct "clone" available.
*   **Best For**: Users who want *exactly* MS Paint on Mac.

### 2. Seashore
*   **Description**: A native Cocoa image editor based on GIMP's technology but with a much simpler, native UI.
*   **License**: Open Source (GPL v2).
*   **Status**: Active / Deprioritized. The developer has shifted focus to a commercial successor "Seahorse", but Seashore remains free, open-source, and functional.
*   **UI**: Native Mac feel. Slightly more advanced than Paint (supports layers and alpha channels) but still very approachable compared to GIMP.
*   **File Support**: XCF (GIMP), TIFF, PNG, GIF, JPEG, HEIC.
*   **Stability**: Very stable, native code.
*   **Best For**: Users who want a simple native app but might appreciate layers (e.g., for transparency).

### 3. Pinta
*   **Description**: An open-source clone of Paint.NET (which itself is a "Paint on steroids").
*   **License**: Open Source (MIT).
*   **Status**: Active development (Recent release Nov 2025).
*   **UI**: Simple, but uses GTK so it looks slightly less "native" to Mac than Paintbrush/Seashore.
*   **File Support**: Broad support (OpenRaster, etc.).
*   **Stability**: Historically had issues on Mac due to Mono framework, but recent versions (3.0+) have specific Mac fixes.
*   **Best For**: Users who want a bit more power (effects, adjustments) while keeping the classic Paint workflow.

## Other Mentions

*   **Seahorse**: The commercial successor to Seashore. Not open source. Low cost, rewritten in Swift for modern macOS (13+).
*   **Paint X Lite**: Free version of a paid app. Simple, but likely proprietary/ad-supported.
*   **GIMP**: Too complex for this specific "MS Paint" requirement (steep learning curve, non-native UI).

## Summary Table

| App | Open Source | UI Feel | Active? | Complexity |
| :--- | :--- | :--- | :--- | :--- |
| **Paintbrush** | Yes (GPL) | Native / Retro | Maintenance | Low (Exact Match) |
| **Seashore** | Yes (GPL) | Native / Modern | Yes (Slow) | Low-Medium |
| **Pinta** | Yes (MIT) | Cross-Platform | Yes | Medium |
