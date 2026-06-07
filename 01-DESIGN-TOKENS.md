# Design Tokens - FoodHub Design System

Comprehensive design tokens for the FoodHub food delivery application. All tokens follow a consistent naming convention and are organized by category.

## 📋 Table of Contents

- [Color Tokens](#color-tokens)
- [Typography Tokens](#typography-tokens)
- [Spacing Tokens](#spacing-tokens)
- [Shadow Tokens](#shadow-tokens)
- [Border Radius](#border-radius)
- [Opacity](#opacity)

---

## 🎨 Color Tokens

### Primary Colors

| Token Name | Hex Code | RGB | Usage |
|------------|----------|-----|-------|
| `primary-red` | `#FF6B35` | rgb(255, 107, 53) | Primary CTAs, buttons, highlights |
| `primary-orange` | `#FFA500` | rgb(255, 165, 0) | Accents, badges, urgent info |

### Neutral Colors

| Token Name | Hex Code | RGB | Usage |
|------------|----------|-----|-------|
| `white` | `#FFFFFF` | rgb(255, 255, 255) | Backgrounds, cards, text contrast |
| `dark-gray` | `#1A1A1A` | rgb(26, 26, 26) | Primary text, headings |
| `medium-gray` | `#6B6B6B` | rgb(107, 107, 107) | Secondary text, descriptions |
| `light-gray` | `#F5F5F5` | rgb(245, 245, 245) | Background sections, dividers |
| `border` | `#E0E0E0` | rgb(224, 224, 224) | Borders, dividers |
| `divider` | `#CCCCCC` | rgb(204, 204, 204) | Light dividers |

### Functional Colors

| Token Name | Hex Code | RGB | Usage |
|------------|----------|-----|-------|
| `success` | `#4CAF50` | rgb(76, 175, 80) | Success states, confirmations |
| `warning` | `#FFC107` | rgb(255, 193, 7) | Star ratings, warnings |
| `error` | `#E53935` | rgb(229, 57, 53) | Errors, alerts, cancellations |
| `info` | `#2196F3` | rgb(33, 150, 243) | Links, informational elements |

### State Colors

| Token Name | Hex Code | RGB | Usage |
|------------|----------|-----|-------|
| `hover` | `#E55A2B` | rgb(229, 90, 43) | Hover states (darker red) |
| `active` | `#CC4A22` | rgb(204, 74, 34) | Active states (darkest red) |
| `disabled` | `#CCCCCC` | rgb(204, 204, 204) | Disabled states |

---

## 🔤 Typography Tokens

### Font Family

**Primary:** Inter, Segoe UI, Helvetica Neue, Arial, sans-serif

### Font Sizes

| Size | Value |
|------|-------|
| xs | 12px |
| sm | 14px |
| base | 16px |
| lg | 20px |
| xl | 24px |
| 2xl | 32px |

### Font Weights

| Weight | Value |
|--------|-------|
| Regular | 400 |
| Medium | 500 |
| Semibold | 600 |
| Bold | 700 |

### Typography Scale

| Scale | Size | Weight | Line Height | Usage |
|-------|------|--------|-------------|-------|
| `display` | 32px | 700 | 40px | App title, main headings |
| `heading-1` | 24px | 700 | 32px | Screen titles |
| `heading-2` | 20px | 600 | 28px | Section headers |
| `heading-3` | 16px | 600 | 24px | Card titles |
| `body-large` | 16px | 400 | 24px | Primary text |
| `body-regular` | 14px | 400 | 22px | Secondary text |
| `body-small` | 12px | 400 | 18px | Tertiary text |
| `button` | 14px | 600 | 20px | Button labels |
| `caption` | 12px | 500 | 16px | Metadata |

---

## 📏 Spacing Tokens

### Base Unit: 8px

| Token | Value | Usage |
|-------|-------|-------|
| `spacing-xs` | 4px | Minimal gaps |
| `spacing-sm` | 8px | Element gaps, small spacing |
| `spacing-md` | 16px | Container padding, card padding |
| `spacing-lg` | 24px | Section spacing |
| `spacing-xl` | 32px | Large section gaps |
| `spacing-2xl` | 48px | Extra large gaps |
| `spacing-3xl` | 64px | Maximum spacing |

---

## 🌙 Shadow Tokens

| Token | Shadow | Usage |
|-------|--------|-------|
| `shadow-sm` | `0px 1px 3px rgba(0, 0, 0, 0.12)` | Subtle elevations |
| `shadow-md` | `0px 2px 8px rgba(0, 0, 0, 0.1)` | Card shadows |
| `shadow-lg` | `0px 4px 12px rgba(0, 0, 0, 0.15)` | Modal shadows |
| `shadow-xl` | `0px 8px 16px rgba(0, 0, 0, 0.2)` | Floating elements |
| `button-hover` | `0px 4px 12px rgba(255, 107, 53, 0.3)` | Button hover state |

---

## 🔲 Border Radius

| Token | Value | Usage |
|-------|-------|-------|
| `radius-none` | 0px | No rounding |
| `radius-sm` | 4px | Badges, small elements |
| `radius-md` | 8px | Buttons, inputs, cards |
| `radius-lg` | 12px | Large cards, modal corners |
| `radius-full` | 9999px | Circular buttons, avatars |

---

## 👁️ Opacity

| Token | Value | Usage |
|-------|-------|-------|
| `opacity-disabled` | 0.5 | Disabled states |
| `opacity-hover` | 0.8 | Hover effects |
| `opacity-focus` | 0.9 | Focus states |
| `opacity-overlay` | 0.5 | Modal overlays |

---

## JSON Format

All tokens are available in JSON format in the `TOKENS/` folder for easy import into design tools and development environments.

**Files:**
- `colors.json`
- `typography.json`
- `spacing.json`
- `shadows.json`
