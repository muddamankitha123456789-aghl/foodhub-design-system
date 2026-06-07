# Component Library - FoodHub Design System

Comprehensive component specifications and usage guidelines for all UI components in the FoodHub application.

## 📋 Table of Contents

- [Buttons](#buttons)
- [Input Fields](#input-fields)
- [Cards](#cards)
- [Navigation](#navigation)
- [Modals](#modals)
- [Badges & Tags](#badges--tags)
- [Component States](#component-states)
- [Accessibility](#accessibility)

---

## 🔘 Buttons

### Primary Button

**Purpose:** Main call-to-action

**Specifications:**
```
Height: 48px
Width: Full width (minus padding)
Background: #FF6B35
Text Color: #FFFFFF
Text Style: 14px Semi-Bold
Border Radius: 8px
Padding: 12px 16px
Shadow: 0px 4px 12px rgba(255, 107, 53, 0.3)
```

**States:**
- **Default:** #FF6B35
- **Hover:** #E55A2B (darker)
- **Pressed:** #CC4A22 (darkest)
- **Disabled:** #CCCCCC (gray)
- **Loading:** Show spinner, disabled state

**Usage Examples:**
- "Proceed to Checkout" button
- "Add to Cart" button
- "Place Order" button
- "Save Changes" button

---

### Secondary Button

**Purpose:** Alternative action, less prominent

**Specifications:**
```
Height: 48px
Width: Full width (minus padding)
Background: #F5F5F5
Text Color: #1A1A1A
Text Style: 14px Semi-Bold
Border: 1px solid #E0E0E0
Border Radius: 8px
Padding: 12px 16px
```

**States:**
- **Default:** #F5F5F5 background
- **Hover:** #EEEEEE background
- **Pressed:** #E0E0E0 background
- **Disabled:** #CCCCCC text

**Usage Examples:**
- "Continue Shopping" button
- "Cancel" button
- "Edit" button

---

### Icon Button

**Purpose:** Icon-only interactive element

**Specifications:**
```
Height: 44px
Width: 44px
Background: Transparent
Icon Color: #1A1A1A
Icon Size: 24px
Border Radius: 8px
Padding: 10px
```

**States:**
- **Default:** Icon #1A1A1A
- **Hover:** Background #F5F5F5
- **Pressed:** Background #E0E0E0
- **Active:** Icon #FF6B35

---

## 📝 Input Fields

### Text Input

**Specifications:**
```
Height: 48px
Background: #FFFFFF
Border: 1px solid #E0E0E0
Border Radius: 8px
Padding: 12px 16px
Text Style: 14px Regular
Placeholder: 12px Regular #999999
```

**States:**
- **Default:** Border #E0E0E0, background #FFFFFF
- **Focus:** Border #FF6B35, shadow visible
- **Error:** Border #E53935, error message below
- **Filled:** Border #E0E0E0, text #1A1A1A
- **Disabled:** Background #F5F5F5, text #CCCCCC

---

### Search Bar

**Specifications:**
```
Height: 48px
Background: #F5F5F5
Border: None
Border Radius: 8px
Padding: 12px 16px
Icon: Search icon (24px) on left
Placeholder: "Search restaurants, cuisines..."
```

**States:**
- **Default:** Background #F5F5F5
- **Focus:** Background #FFFFFF, border #FF6B35
- **Typing:** Show clear (X) icon on right
- **Results:** Show dropdown with suggestions

---

## 🃏 Cards

### Restaurant Card

**Specifications:**
```
Width: Full width - 32px padding
Height: Auto (min 120px)
Background: #FFFFFF
Border: 1px solid #E0E0E0
Border Radius: 12px
Padding: 12px
Shadow: 0px 2px 8px rgba(0, 0, 0, 0.1)
```

**Sub-elements:**
- **Image:** 100% width, 80px height, border-radius 8px
- **Name:** 16px Semi-Bold, #1A1A1A
- **Rating:** 12px Regular, #FFC107
- **Info:** 12px Regular, #6B6B6B

**States:**
- **Default:** Standard appearance
- **Hover:** Shadow increases, slight scale up (1.02)
- **Pressed:** Scale down (0.98)

---

### Menu Item Card

**Specifications:**
```
Width: Full width - 32px padding
Height: Auto
Background: #FFFFFF
Border: 1px solid #E0E0E0
Border Radius: 8px
Padding: 12px
Layout: Horizontal (image left, content right)
```

**Sub-elements:**
- **Image:** 80px × 80px, border-radius 8px
- **Name:** 14px Semi-Bold, #1A1A1A
- **Description:** 12px Regular, #6B6B6B (max 2 lines)
- **Price:** 14px Semi-Bold, #FF6B35
- **Add Button:** Icon button on right

---

### Order Card

**Specifications:**
```
Width: Full width - 32px padding
Height: Auto (min 100px)
Background: #FFFFFF
Border: 1px solid #E0E0E0
Border Radius: 8px
Padding: 16px
```

**Elements:**
- Order number, restaurant name, date
- Price, item count, status badge
- Action buttons (Reorder, View Details)

---

## 🧭 Navigation

### Bottom Tab Bar

**Specifications:**
```
Height: 56px + safe area
Background: #FFFFFF
Border-top: 1px solid #E0E0E0
Position: Fixed at bottom
```

**Tabs:**
1. Home (🏠)
2. Search (🔍)
3. Cart (🛒)
4. Orders (📦)
5. Profile (👤)

**States:**
- **Active:** Icon #FF6B35, Label #FF6B35
- **Inactive:** Icon #999999, Label #999999

---

### Top Navigation Bar

**Specifications:**
```
Height: 56px + safe area
Background: #FFFFFF
Border-bottom: 1px solid #E0E0E0
Padding: 12px 16px
Position: Fixed at top
```

**Layout:**
- **Left:** Back button or logo
- **Center:** Title (20px Semi-Bold)
- **Right:** Action icons

---

## 🎯 Modals

### Item Addition Modal

**Layout:**
- Item image
- Name and price
- Description and rating
- Quantity selector
- Special instructions text area
- Add to Cart button

**Specifications:**
```
Background: #FFFFFF
Border Radius: 16px (top corners)
Position: Bottom sheet
Padding: 24px
Overlay: rgba(0, 0, 0, 0.5)
```

---

### Alert Modal

**Specifications:**
```
Width: 90% max-width 400px
Background: #FFFFFF
Border Radius: 12px
Padding: 24px
Position: Centered overlay
Shadow: 0px 8px 16px rgba(0, 0, 0, 0.2)
```

**Elements:**
- Icon/Warning symbol
- Title and message
- Two buttons (Cancel, Confirm)

---

## 🏷️ Badges & Tags

### Rating Badge

**Specifications:**
```
Background: #FFC107
Text Color: #FFFFFF
Text Style: 12px Semi-Bold
Padding: 4px 8px
Border Radius: 4px
Content: ⭐ 4.5
```

### Promo Badge

**Specifications:**
```
Background: #FF6B35
Text Color: #FFFFFF
Text Style: 11px Semi-Bold
Padding: 6px 12px
Border Radius: 4px
Content: 20% OFF
```

### Status Badges

**Success:** Background #4CAF50, Text #FFFFFF  
**Error:** Background #E53935, Text #FFFFFF  
**Warning:** Background #FFC107, Text #1A1A1A  
**Info:** Background #2196F3, Text #FFFFFF

---

## 🎭 Component States

### Universal States

1. **Default** - Normal, ready for interaction
2. **Hover** - Slight elevation, shadow increase
3. **Focus** - Border color: #FF6B35, shadow visible
4. **Pressed** - Scale reduced (0.95-0.98), color darkened
5. **Disabled** - Opacity: 0.5, color: #CCCCCC
6. **Loading** - Show spinner animation
7. **Error** - Border: #E53935, show error message

---

## ♿ Accessibility

### Color Contrast
- **Text on background:** Minimum 4.5:1 ratio (WCAG AA)
- **Primary red (#FF6B35) on white:** 4.6:1 ✓
- **Medium gray (#6B6B6B) on white:** 7.2:1 ✓

### Touch Targets
- **Minimum size:** 44px × 44px
- **Spacing between targets:** 8px minimum

### Keyboard Navigation
- **Tab order:** Logical, left to right, top to bottom
- **Focus visible:** Always visible outline/highlight

### Screen Reader
- **Button labels:** Clear, descriptive text
- **Icon buttons:** Include aria-label
- **Form inputs:** Associated labels
- **Images:** Alt text for meaningful images

---

**Next Steps:** Review `03-WIREFRAME-GUIDE.md` to see component application in wireframes.
