# Figma Setup Guide - FoodHub Design System

Step-by-step instructions to set up your FoodHub design system in Figma with components, design tokens, and wireframes.

## 📋 Table of Contents

- [Getting Started](#getting-started)
- [File Structure Setup](#file-structure-setup)
- [Installing Plugins](#installing-plugins)
- [Importing Design Tokens](#importing-design-tokens)
- [Creating Components](#creating-components)
- [Building Wireframes](#building-wireframes)
- [Best Practices](#best-practices)
- [Figma Naming Conventions](#figma-naming-conventions)
- [Troubleshooting](#troubleshooting)

---

## 🚀 Getting Started

### Prerequisites
- ✅ Figma account (free or paid)
- ✅ Figma desktop app or browser access
- ✅ Design tokens from this repository
- ✅ ~2-3 hours for complete setup

### What You'll Create
- ✅ Main design system file
- ✅ Component library (reusable components)
- ✅ Design tokens (colors, typography, spacing)
- ✅ 5 wireframe screens
- ✅ Shared library for team collaboration

---

## 📁 File Structure Setup

### Step 1: Create Main Figma File

1. **Go to Figma dashboard:** https://figma.com/files
2. **Click "New File"** → Name: **"FoodHub - Design System"**
3. **Create 6 pages:**
   - `1 - Design Tokens` (colors, typography, spacing)
   - `2 - Components` (all reusable components)
   - `3 - Screen 1 - Home`
   - `4 - Screen 2 - Restaurant Details`
   - `5 - Screen 3 - Cart`
   - `6 - Screen 4 - Profile`
   - `7 - Screen 5 - Order Tracking`

### Step 2: Set Up File Preferences

1. **Right-click on file name** → **File settings**
2. **Enable:**
   - ✅ "Show all assets (Teams)" for shared components
   - ✅ "Default prototype device" → iPhone 14 Pro (390x844)
3. **Set grid:**
   - Base grid: 8px
   - Column: 8 columns
   - Row: 8px

---

## 🔌 Installing Plugins

### Plugin 1: Tokens Studio (FREE - ESSENTIAL)

**Purpose:** Import and sync design tokens

**Installation:**
1. Open Figma file
2. Click **"Assets"** panel (top right)
3. Click **"Plugins"** → **"Search plugins"**
4. Search: **"Tokens Studio"** by Design Tokens
5. Click **"Install"**
6. Open plugin: **Main menu** → **"Plugins"** → **"Tokens Studio"** → **"Open"**

**Initial Setup:**
1. Click **"Settings"** (gear icon)
2. **Choose storage:** "GitHub" or "Local"** (Local for now)
3. Click **"Reload"**

---

### Plugin 2: Figma Tokens Importer (OPTIONAL)

**Purpose:** Direct JSON import

**Installation:**
1. Same process as above
2. Search: **"Figma Tokens"**
3. Install and open

---

### Plugin 3: Master (FREE - RECOMMENDED)

**Purpose:** Batch operations on components

**Installation:**
1. Search: **"Master"**
2. Click **"Install"**

---

## 📥 Importing Design Tokens

### Manual Token Setup (If no plugin)

#### Page: 1 - Design Tokens

**Section 1: Colors**

1. **Create color swatches:**
   - Select **"Ellipse" tool** (E)
   - Draw 5 circles (120px diameter)
   - Arrange in a row

2. **Set colors:**
   - Primary Red: `#FF6B35`
   - Primary Orange: `#FFA500`
   - Success Green: `#4CAF50`
   - Warning Yellow: `#FFC107`
   - Error Red: `#E53935`

3. **Add labels:**
   - Add text below each color
   - Font: Inter, 12px Regular
   - Include hex code

**Example Layout:**
```
[Red]     [Orange]   [Green]    [Yellow]   [Red]
#FF6B35   #FFA500    #4CAF50    #FFC107    #E53935
```

**Section 2: Typography**

1. **Create text examples:**

```
Display - 32px Semi-Bold
The quick brown fox jumps over the lazy dog

Heading 1 - 24px Bold
The quick brown fox jumps over the lazy dog

Heading 2 - 20px Semi-Bold
The quick brown fox jumps over the lazy dog

Body Large - 16px Regular
The quick brown fox jumps over the lazy dog

Body Regular - 14px Regular
The quick brown fox jumps over the lazy dog

Body Small - 12px Regular
The quick brown fox jumps over the lazy dog

Button - 14px Semi-Bold
The quick brown fox jumps over the lazy dog

Caption - 12px Medium
The quick brown fox jumps over the lazy dog
```

2. **Add to Figma library:**
   - Select each text
   - **Right-click** → **"Create component"** (Ctrl+Alt+K)
   - Name: `Typography/Display`, `Typography/H1`, etc.

**Section 3: Spacing & Shadows**

1. **Create spacing guide:**
   - Draw rectangles showing 8px, 16px, 24px, 32px
   - Label each

2. **Create shadow examples:**
   - Create squares with different shadows
   - Label: Shadow SM, MD, LG, XL

---

## 🧩 Creating Components

### Page: 2 - Components

**Organize in sections:**
```
Buttons
├─ Primary
├─ Secondary
├─ Icon
└─ Text

Inputs
├─ Text Input
├─ Search Bar
└─ Text Area

Cards
├─ Restaurant Card
├─ Menu Item Card
└─ Order Card

Badges
├─ Rating Badge
├─ Promo Badge
└─ Status Badge

Navigation
├─ Tab Bar
└─ Top Bar

Modals
├─ Item Addition
└─ Alert
```

### Creating Primary Button Component

**Step 1: Design the button**

1. Select **"Rectangle" tool** (R)
2. Draw: **348px width × 48px height** (at 16px safe area)
3. Properties:
   - **Fill:** `#FF6B35` (primary red)
   - **Corner radius:** 8px
   - **Shadow:** `0px 4px 12px rgba(255, 107, 53, 0.3)`

**Step 2: Add text**

1. Select **"Text" tool** (T)
2. Type: "Proceed to Checkout" (or placeholder text)
3. Style:
   - **Font:** Inter
   - **Size:** 14px
   - **Weight:** Semi-Bold (600)
   - **Color:** #FFFFFF
   - **Align:** Center

3. **Center text inside button:**
   - Select both button and text
   - **Align vertically & horizontally centered**

**Step 3: Convert to component**

1. **Select button + text** (Ctrl/Cmd + A)
2. **Right-click** → **"Create component"** (Ctrl+Alt+K)
3. **Name:** `Button/Primary`
4. **Add description:** "Main call-to-action button"

**Step 4: Create component variants**

1. **Right-click component** → **"Add variant"**
2. **Create variants:**
   - Default (already created)
   - Hover: Background `#E55A2B`
   - Pressed: Background `#CC4A22`, scale 0.98
   - Disabled: Background `#CCCCCC`, opacity 0.5
   - Loading: Add spinner icon

**Variant Property Setup:**
1. **Select variant set**
2. **Right-click** → **"Edit component set"**
3. **Click "+" next to property name**
4. **Add property:** `State`
5. **Add values:** Default, Hover, Pressed, Disabled

---

### Creating Restaurant Card Component

**Step 1: Design card structure**

```
┌─────────────────────────┐
│ [Image - 80px h]        │
│ Pizza Palace            │
│ ⭐ 4.5 (234) • 📍 2km   │
│ 30-40 mins • ₹300 min   │
└─────────────────────────┘
```

**Step 2: Build card**

1. **Rectangle (card background):**
   - Width: Full width (depends on device)
   - Height: Auto (~120px)
   - Fill: #FFFFFF
   - Border: 1px #E0E0E0
   - Radius: 12px
   - Padding: 12px all sides

2. **Add image placeholder:**
   - Rectangle: Full width × 80px
   - Fill: #F5F5F5
   - Radius: 8px
   - Add text: "Image"

3. **Add text layers:**
   - Restaurant name: 16px Semi-Bold
   - Rating: 12px Regular
   - Info: 12px Regular

4. **Group elements:**
   - Select all
   - **Ctrl+G** (Group)
   - Name: "Restaurant Card"

**Step 3: Convert to component**

1. **Right-click group** → **"Create component"**
2. **Name:** `Cards/Restaurant`
3. **Add description:** "Restaurant listing card with image, name, rating, and info"

---

## 🎨 Building Wireframes

### Page: 3 - Screen 1 - Home

**Step 1: Set up frame**

1. **Select "Frame" tool** (F)
2. **Choose preset:** iPhone 14 Pro (390 × 844) or custom 375 × 812
3. **Name frame:** "Home - Default"
4. **Enable prototyping:**
   - Right-click frame
   - Set background: #FFFFFF

**Step 2: Add safe area guides**

1. **Top safe area:** Ruler at 44px (status bar)
2. **Bottom safe area:** Ruler at 812px - 56px = 756px (tab bar)
3. **Horizontal guides:** At 16px (left/right padding)

**Step 3: Build layout**

1. **Add Top Navigation (56px):**
   - Rectangle: 390 × 56px
   - Fill: #FFFFFF
   - Border-bottom: 1px #E0E0E0
   - Add text: "HOME"
   - Add location icon

2. **Add Search Bar (48px):**
   - Rectangle: 358 × 48px (390 - 32px padding)
   - Fill: #F5F5F5
   - Radius: 8px
   - Add search icon
   - Add placeholder text

3. **Add Restaurant Cards:**
   - Insert Restaurant Card component (created earlier)
   - Duplicate 3-4 times
   - Space 16px apart
   - Group into "Restaurant List"

4. **Add Bottom Tab Bar (56px):**
   - Rectangle: 390 × 56px (+ safe area)
   - Fill: #FFFFFF
   - Border-top: 1px #E0E0E0
   - Add 5 tab items with icons
   - Active tab: #FF6B35

**Step 4: Convert frame to component**

1. **Right-click frame** → **"Create component"**
2. **Name:** `Screens/Home`
3. This makes it reusable and shareable

---

### Page: 4 - Screen 2 - Restaurant Details

**Repeat similar process:**

1. Create frame (375 × 812)
2. Add header (56px)
3. Add hero image section (280px)
4. Add info cards
5. Add category tabs (sticky)
6. Add menu items (using Menu Item Card component)
7. Add sticky "Add to Cart" button at bottom

---

### Page: 5 - Screen 3 - Cart

**Repeat similar process:**

1. Create frame
2. Add header
3. Add restaurant info
4. Add cart items (using Order Card component)
5. Add price breakdown
6. Add "Proceed to Checkout" button

---

### Page: 6 - Screen 4 - Profile

**Repeat similar process:**

1. Create frame
2. Add header
3. Add user info card
4. Add saved addresses section
5. Add quick actions menu
6. Add logout button

---

### Page: 7 - Screen 5 - Order Tracking

**Repeat similar process:**

1. Create frame
2. Add header with order number
3. Add status timeline
4. Add delivery timer
5. Add rider info
6. Add map placeholder
7. Add order summary

---

## ✨ Best Practices

### 1. Use Auto Layout

**For buttons:**
1. Select button + text
2. **Right-click** → **"Add auto layout"** (Shift+A)
3. **Settings:**
   - Direction: Horizontal
   - Alignment: Center
   - Gap: 8px

**Benefits:**
- ✅ Automatically resize when text changes
- ✅ Easy variant creation
- ✅ Responsive design ready

### 2. Use Constraints

1. **Select element inside frame**
2. **Right panel** → **"Constraints"**
3. **Set to:**
   - Horizontal: Left (fixed) or Stretch (responsive)
   - Vertical: Top (fixed) or Stretch (responsive)

**Example for full-width buttons:**
- Horizontal: Stretch
- Vertical: Fixed

### 3. Organize with Groups

**Create logical hierarchy:**
```
Home Screen
├─ Status Bar
├─ Top Navigation
├─ Search Section
├─ Restaurants Container
│  ├─ Restaurant Card 1
│  ├─ Restaurant Card 2
│  └─ Restaurant Card 3
└─ Bottom Tab Bar
```

### 4. Use Component Sets

**Group similar components:**
- `Button/*` - All button variants
- `Input/*` - All input variants
- `Cards/*` - All card types
- `Screens/*` - All screen templates

### 5. Documentation

**Add component descriptions:**
1. **Right-click component**
2. **"Edit component"**
3. **Add description:**
   ```
   Primary button for main CTAs
   - Size: 48px height
   - Width: Full width
   - States: Default, Hover, Pressed, Disabled
   ```

---

## 📛 Figma Naming Conventions

### Component Naming Structure

**Format:** `Category/Type/State` or `Category/Type/Variant`

**Examples:**
```
Button/Primary/Default
Button/Primary/Hover
Button/Primary/Disabled

Input/Text/Default
Input/Text/Focus
Input/Text/Error

Card/Restaurant/Default
Card/Menu Item/Default

Badge/Rating/Default
Badge/Promo/Default
Badge/Status/Success
Badge/Status/Error

Navigation/Tab Bar/Default
Navigation/Top Bar/Default

Modal/Item Addition/Default
Modal/Alert/Confirm

Screen/Home/Mobile
Screen/Restaurant Details/Mobile
```

### Frame Naming

**Format:** `ScreenName - Variant - Resolution`

**Examples:**
```
Home - Default - Mobile 375
Home - Empty State - Mobile 375
Restaurant Details - Scroll - Mobile 375
Cart - Empty - Mobile 375
Profile - Default - Mobile 375
```

### Layer Naming

**Use clear, descriptive names:**
```
✅ GOOD
- Button Container
- Text Label
- Restaurant Name
- Rating Stars
- Delivery Time

❌ AVOID
- Group 1
- Shape
- Text
- Layer 42
```

---

## 🔧 Advanced Features

### Prototyping

**Create interactive prototype:**

1. **Select frame**
2. **Right panel** → **"Prototype"**
3. **Add interaction:**
   - Trigger: On Click
   - Action: Navigate to Screen 2
   - Animation: Smart Animate

### Responsive Variants

**Create variants for different screen sizes:**

1. Create component at 375px
2. Right-click → **"Add variant"**
3. Edit variant for 320px (adjust layout)
4. Create property: "Screen Size"
5. Values: 320px, 375px, 428px

### Shared Library

**Make components available to team:**

1. **Right-click any component**
2. **"Publish library"**
3. **Team can import from Assets**

---

## 🐛 Troubleshooting

### Issue: Components not showing in Assets

**Solution:**
1. Make sure component is on a "Main component" page
2. Right-click → **"Edit component"** (green dot = main)
3. Ensure proper naming with `/` separators
4. Refresh Figma: **Cmd+R** or **Ctrl+Shift+R**

### Issue: Text overflowing in components

**Solution:**
1. Enable Auto Layout on text container
2. Set max-width constraint
3. Use "Truncate text" option
4. Add proper padding

### Issue: Grid not visible

**Solution:**
1. **View menu** → **"Show layout grid"** (Cmd+' or Ctrl+')
2. Or right-click canvas → **"Canvas settings"**
3. Ensure grid is enabled

### Issue: Prototype interactions not working

**Solution:**
1. Select source element
2. Right panel → **"Prototype"** tab
3. Add interaction from dropdown
4. Ensure destination frame is selected
5. Test in Figma Viewer (▶ button)

---

## 📊 Component Creation Checklist

- [ ] **Buttons**
  - [ ] Primary Button (4 states)
  - [ ] Secondary Button (4 states)
  - [ ] Icon Button (4 states)
  - [ ] Text Button (4 states)

- [ ] **Inputs**
  - [ ] Text Input (5 states: Default, Focus, Error, Filled, Disabled)
  - [ ] Search Bar (4 states)
  - [ ] Text Area (5 states)

- [ ] **Cards**
  - [ ] Restaurant Card
  - [ ] Menu Item Card
  - [ ] Order Card

- [ ] **Navigation**
  - [ ] Tab Bar (with active/inactive states)
  - [ ] Top Bar (header)

- [ ] **Modals**
  - [ ] Item Addition Modal
  - [ ] Alert Modal
  - [ ] Confirmation Modal

- [ ] **Badges**
  - [ ] Rating Badge
  - [ ] Promo Badge
  - [ ] Status Badges (Success, Error, Warning, Info)

- [ ] **Screens**
  - [ ] Home/Dashboard
  - [ ] Restaurant Details
  - [ ] Cart
  - [ ] User Profile
  - [ ] Order Tracking

---

## 📚 Resources

- **Figma Help Center:** https://help.figma.com
- **Design Tokens:** See `TOKENS/` folder
- **Component Specs:** See `02-COMPONENT-LIBRARY.md`
- **Wireframe Guide:** See `03-WIREFRAME-GUIDE.md`

---

## 🎯 Timeline

**Estimated completion:** 2-3 hours

- Setup & Plugins: 20 minutes
- Design Tokens: 30 minutes
- Button Components: 30 minutes
- Card Components: 30 minutes
- Input/Navigation Components: 30 minutes
- 5 Wireframe Screens: 30-60 minutes
- Testing & Refinement: 20 minutes

---

**Ready to start?** Begin with "File Structure Setup" and work through each section sequentially!

**Need help?** Refer to the component specs in `02-COMPONENT-LIBRARY.md` or wireframe guides in `03-WIREFRAME-GUIDE.md`.
