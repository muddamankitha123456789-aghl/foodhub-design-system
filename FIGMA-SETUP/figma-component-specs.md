# Figma Component Specifications - FoodHub Design System

Detailed technical specifications for building components in Figma.

## 🧩 Component Building Guide

### Primary Button - Step by Step

**Visual:**
```
┌──────────────────────────────────┐
│  Proceed to Checkout             │  ← 48px height
└──────────────────────────────────┘
```

**Figma Steps:**

1. **Create Rectangle**
   - Width: 348px (full width - 16px padding on each side)
   - Height: 48px
   - Fill: #FF6B35
   - Corner radius: 8px
   - Shadow: `0px 4px 12px rgba(255, 107, 53, 0.3)`

2. **Add Text Layer**
   - Text: "Proceed to Checkout"
   - Font: Inter
   - Size: 14px
   - Weight: Semi-Bold (600)
   - Color: #FFFFFF
   - Line height: 20px

3. **Apply Auto Layout**
   - Select both layers
   - Shift + A (or Right-click → Add auto layout)
   - Direction: Horizontal
   - Align items: Center
   - Justify content: Center
   - Gap: 0px

4. **Create Component**
   - Select all
   - Ctrl + Alt + K (or Right-click → Create component)
   - Name: `Button/Primary`
   - Description: "Primary button for main CTAs. 48px height, full width."

5. **Add Variants**
   - Right-click component → "Add variant"
   - Create property: "State"
   - Values: Default, Hover, Pressed, Disabled

**Variant Details:**

| State | Background | Text Color | Shadow |
|-------|------------|------------|--------|
| Default | #FF6B35 | #FFFFFF | Yes |
| Hover | #E55A2B | #FFFFFF | Increased |
| Pressed | #CC4A22 | #FFFFFF | Reduced |
| Disabled | #CCCCCC | #999999 | None |

---

### Search Bar - Step by Step

**Visual:**
```
┌──────────────────────────────────┐
│ 🔍  Search restaurants, food     │  ← 48px height
└──────────────────────────────────┘
```

**Figma Steps:**

1. **Create Container with Auto Layout**
   - Width: 358px
   - Height: 48px
   - Fill: #F5F5F5
   - Border radius: 8px
   - Padding: 12px 16px
   - Auto layout: Horizontal, gap 8px

2. **Add Search Icon**
   - Icon: 24px × 24px
   - Color: #999999
   - Component: `Icon/Search`

3. **Add Text (Placeholder)**
   - Text: "Search restaurants, food"
   - Font: Inter 14px Regular
   - Color: #999999
   - Flex: Grows to fill space

4. **Create Component**
   - Name: `Input/Search`
   - Description: "Search bar for restaurants and cuisine filtering"

5. **Add Variants**
   - Default (shown above)
   - Focused: Background #FFFFFF, border #FF6B35
   - Typing: Show clear (X) icon on right

---

### Restaurant Card - Step by Step

**Visual:**
```
┌──────────────────────────────────┐
│  [Image - 80px height]           │
│  Pizza Palace                    │
│  ⭐ 4.5 (234) • 📍 2km away      │
│  30-40 mins • ₹300 minimum       │
└──────────────────────────────────┘
```

**Figma Steps:**

1. **Create Main Container**
   - Width: Full (depending on frame)
   - Height: Auto
   - Fill: #FFFFFF
   - Border: 1px #E0E0E0
   - Border radius: 12px
   - Padding: 12px
   - Auto layout: Vertical, gap 8px

2. **Add Image Placeholder**
   - Rectangle: Full width × 80px
   - Fill: #F5F5F5
   - Border radius: 8px
   - Add text: "[Image]"

3. **Add Restaurant Name**
   - Text: "Pizza Palace"
   - Font: Inter 16px Semi-Bold
   - Color: #1A1A1A

4. **Add Info Row 1 (Rating & Distance)**
   - Auto layout: Horizontal
   - Gap: 8px
   - Items:
     - ⭐ 4.5 (234 reviews) - 12px Regular
     - • - Separator
     - 📍 2km away - 12px Regular
   - Color: #FFC107 (rating), #6B6B6B (rest)

5. **Add Info Row 2 (Delivery & Min Order)**
   - Auto layout: Horizontal
   - Gap: 8px
   - Items:
     - ⏱️ 30-40 mins - 12px Regular
     - • - Separator
     - ₹300 minimum - 12px Regular
   - Color: #6B6B6B

6. **Create Component**
   - Name: `Cards/Restaurant`
   - Description: "Restaurant listing card with image, name, rating, delivery info"

7. **Add Variants (Optional)**
   - Default
   - Hover (shadow increase)
   - Loading (skeleton state)

---

### Tab Bar Navigation - Step by Step

**Visual:**
```
🏠 │ 🔍 │ 🛒 │ 📦 │ 👤
Home Search Cart Orders Profile
```

**Figma Steps:**

1. **Create Container**
   - Width: Full width (390px)
   - Height: 56px + safe area (8px)
   - Fill: #FFFFFF
   - Border-top: 1px #E0E0E0
   - Auto layout: Horizontal, distributed space-between

2. **Create Tab Item Component** (First)
   - Auto layout: Vertical
   - Align items: Center
   - Gap: 4px
   - Padding: 8px 0
   - Add icon: 24px
   - Add label: 10px Regular
   - Color: #999999 (default)

3. **Duplicate for 5 tabs**
   - Change icons and labels
   - First tab (Home): Color #FF6B35 (active)
   - Rest: Color #999999 (inactive)

4. **Group all tabs**
   - Name: "Tab Bar"
   - Create component
   - Name: `Navigation/TabBar`

5. **Add Variants**
   - Variant property: "Active Tab"
   - Values: Home, Search, Cart, Orders, Profile
   - Each variant shows different active tab

---

## 🎨 Design Tokens in Figma

### Applying Colors from Tokens

**Using Tokens Studio Plugin:**

1. **Open Tokens Studio**
   - Plugins → Tokens Studio

2. **Create token set (tokens.json)**
   ```json
   {
     "color": {
       "primary": {
         "red": { "value": "#FF6B35", "type": "color" }
       }
     }
   }
   ```

3. **Apply to component**
   - Select component fill
   - Click color in design tokens
   - Token is linked and syncs across components

### Manual Token Application

1. **Create a "Design Tokens" page**
2. **Create color swatches**
   - Name each: `Color/Primary/Red`, `Color/Neutral/DarkGray`, etc.
3. **Use in components**
   - Copy hex codes from swatches
   - Apply to fills, strokes, text

---

## 📦 Component Organization

### Recommended File Structure

```
FoodHub - Design System
├─ 1. Design Tokens
│  ├─ Colors
│  ├─ Typography
│  └─ Spacing & Shadows
│
├─ 2. Components
│  ├─ Buttons
│  ├─ Inputs
│  ├─ Cards
│  ├─ Navigation
│  ├─ Modals
│  └─ Badges
│
├─ 3. Screen 1 - Home
├─ 4. Screen 2 - Restaurant Details
├─ 5. Screen 3 - Cart
├─ 6. Screen 4 - Profile
└─ 7. Screen 5 - Order Tracking
```

---

## ✅ Component Checklist

### Buttons (16 total components with variants)
- [ ] Primary Button (4 states)
- [ ] Secondary Button (4 states)
- [ ] Icon Button (4 states)
- [ ] Text Button (4 states)

### Inputs (13 total components with variants)
- [ ] Text Input (5 states)
- [ ] Search Bar (3 states)
- [ ] Text Area (5 states)

### Cards (3 total components)
- [ ] Restaurant Card
- [ ] Menu Item Card
- [ ] Order Card

### Navigation (2 total components)
- [ ] Tab Bar (with 5 active states)
- [ ] Top Bar

### Modals (3 total components)
- [ ] Item Addition Modal
- [ ] Alert Modal
- [ ] Confirmation Modal

### Badges (6 total components)
- [ ] Rating Badge
- [ ] Promo Badge
- [ ] Status Badge - Success
- [ ] Status Badge - Error
- [ ] Status Badge - Warning
- [ ] Status Badge - Info

### Screens (5 total)
- [ ] Home/Dashboard Screen
- [ ] Restaurant Details Screen
- [ ] Cart Screen
- [ ] User Profile Screen
- [ ] Order Tracking Screen

---

## 🎯 Quality Checklist

Before publishing components:

- [ ] All components have descriptive names with `/` separators
- [ ] All components have documentation/descriptions
- [ ] All color values use hex codes from design tokens
- [ ] All typography uses Inter font family
- [ ] All components use 8px grid
- [ ] All rounded corners use 8px or 12px radius
- [ ] All spacing uses 8px, 16px, 24px values
- [ ] All buttons have 4 state variants
- [ ] All inputs have 5 state variants
- [ ] All shadows match token values
- [ ] Auto Layout is applied where appropriate
- [ ] Constraints are set for responsive behavior
- [ ] Components are grouped logically
- [ ] Component preview images are clear

---

**Ready to build?** Start with buttons, then cards, then screens!
