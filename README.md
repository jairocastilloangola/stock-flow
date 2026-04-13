# StockFlow Pro

> Real-time inventory and logistics management system for retail stores and supermarkets — with barcode scanning and voice-powered data entry.

[![Next.js](https://img.shields.io/badge/Next.js-14-black?logo=next.js)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript)](https://typescriptlang.org)
[![Status](https://img.shields.io/badge/Status-Production-brightgreen)]()

---

## Overview

StockFlow Pro streamlines inventory operations for retail environments by replacing manual stock counting and paper-based receiving with a fast, mobile-friendly interface. Features include real-time barcode scanning via device camera and voice-dictated product entry in Spanish.

---

## Key Features

### 📷 Barcode Scanner
- Camera-based scanning using **html5-qrcode**
- Instant product lookup on scan
- Works on mobile and desktop browsers without native app install

### 🎙️ Voice Dictation
- Hands-free product entry using the **Web Speech API**
- Configured for `lang="es-MX"` — optimized for Spanish-speaking warehouse staff
- Reduces data entry errors in high-volume receiving workflows

### 📦 Inventory Management
- Real-time stock levels per product and location
- Receiving workflows: scan → quantity → confirm
- Stock adjustment with reason codes
- Movement history and audit trail

### 📊 Dashboard
- Current stock overview
- Low-stock alerts
- Recent movement feed
- Per-location breakdown

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 14 |
| Language | TypeScript |
| Barcode | html5-qrcode |
| Voice Input | Web Speech API (`es-MX`) |
| Hosting | Vercel |

---

## Use Case

Built for store managers and warehouse operators who need fast, accurate stock control without dedicated hardware. The combination of camera-based scanning and voice dictation allows a single operator to process receiving shipments significantly faster than traditional keyboard-based entry.

---

## Status

✅ **Live in production** — actively used for inventory operations.

---

*Built using Next.js 14 and Claude Code, with a focus on practical usability for non-technical warehouse staff.*
