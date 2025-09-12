# NixOS‑Ultimatum

> *Your last Linux distro — flake‑first, forkable, and battle‑ready.*

Minimalist. Reproducible. Flake‑centric.

> **Note:** this repository is a structured, opinionated starting point for reproducible NixOS configurations. It is meant to be forked and adapted; it *aims* to make repeatable setups easier rather than to provide a single turnkey solution.

---

## Quick tagline

`Flake-first NixOS starter kits — modular profiles & conventions for repeatable, forkable systems.`

---

## Overview

NixOS‑Ultimatum provides an organizational layout and conventions centered on Nix flakes, small reusable modules, and a developer‑friendly structure. The project is intended as a usable, opinionated baseline that people can fork, tweak, and adapt for their own needs.

The project emphasizes:

- **Repeatability:** flake-driven system definitions designed to make rebuilds consistent.
- **Composability:** small, testable modules (desktop, performance, kernel tweaks, etc.) that can be composed or replaced.
- **Fork & customize workflow:** encourage users to fork the org and keep personal changes in their own repositories.

---

## Principles

- **Flake-first:** flakes are the primary unit of distribution and composition.
- **Minimal but opinionated:** sensible defaults, but easy opt‑out for power users.
- **Modular:** small modules with clear responsibilities rather than monolithic configurations.
- **Documented:** every module should include a brief example and a short usage note.
- **Non‑prescriptive branding:** artwork and names are guidance; trademark use is described in `BRAND.md`.

---

## Features

- Opinionated flake layout and conventions for NixOS configurations.
- Minimalist desktop flavors (examples: `minimal`, `dev`, `gamer`, `creative`).
- Performance bundles (scheduler tuning, swappiness, zram, etc.) provided as opt‑in modules.
- A clear structure that encourages forking and adaptation rather than copying or cloning upstream blobs.

---

## TO BE CONTINUED...
