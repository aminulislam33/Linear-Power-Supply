# Design and Development of 12V DC Linear Power Supply

## Objective

To design and implement a linear power supply that converts **220V AC mains input** into a **stable 12V DC regulated output**.

## Overview

This project aims to build a reliable linear power supply suitable for low-power electronic applications. The design ensures proper rectification, filtering, and voltage regulation to maintain a stable output under varying load conditions.

## Components Used

* **220V to 12V Step-Down Transformer**
* **Bridge Rectifier (Diodes)**
* **Filter Capacitors** (to smooth rectified output)
* **BJT (Feedback / Regulation Stage)**

## Working Principle

1. The **transformer** steps down 220V AC to 12V AC.
2. The **bridge rectifier** converts AC to pulsating DC.
3. **Capacitor-based filter** removes ripples and smooths the DC output.
4. A **BJT-based feedback stage** stabilizes the voltage and improves load regulation.

## Result

Achieved a **regulated and stable 12V DC output** suitable for powering embedded and analog circuits.
