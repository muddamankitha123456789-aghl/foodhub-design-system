# Wireframe Guide - FoodHub Design System

Detailed wireframe layouts and specifications for all 5 screens of the FoodHub application.

## 📱 Screen Specifications

### Common Layout Parameters

**Safe Area Padding:**
- Top: 8px (status bar)
- Bottom: 8px + tab bar height
- Left: 16px
- Right: 16px

**Grid:** 8px base unit  
**Container Width:** Full width - 32px (16px padding left + right)

---

## Screen 1: Home/Dashboard

### Purpose
Browse available restaurants, search, and filter options

### Key Elements

**Top Navigation (56px):**
- Left: "HOME" text (20px Semi-Bold)
- Center: Location icon + address (14px Regular)
- Right: More options icon (24px)

**Search Bar (48px):**
- Full width - 32px padding
- Search icon inside (left)
- Placeholder: "Search restaurants, food"

**Filter Pills (optional):**
- Horizontal scroll
- 4-6 filter options
- Height: 32px
- Border Radius: 16px
- Spacing: 8px between pills

**Restaurant Cards:**
- Height: Min 120px
- Border Radius: 12px
- Border: 1px #E0E0E0
- Spacing: 16px vertical
- Image: 80px height
- Show: Rating, delivery time, distance, min order

**Bottom Tab Bar (56px + safe area):**
- 5 fixed tabs: Home, Search, Cart, Orders, Profile
- Active tab: #FF6B35 color

### Interactions
- Tap restaurant → Navigate to Restaurant Details
- Tap search → Open search/filter screen
- Pull to refresh → Reload restaurant list
- Infinite scroll → Load more restaurants

### Empty States
- "No restaurants found" message
- Show illustration
- Suggestion to adjust filters

---

## Screen 2: Restaurant Details

### Purpose
View restaurant information, menu, and add items to cart

### Key Elements

**Header (56px):**
- Left: Back button
- Center: Restaurant name
- Right: More options (24px), Wishlist (24px)

**Hero Image:**
- Full width, 280px height
- Restaurant name overlay (bottom)
- Rating badge overlay (bottom-left)

**Info Cards:**
- Stack with 8px spacing
- Each 16px padding
- Border: 1px #E0E0E0
- Show: Free delivery, delivery time, minimum order

**Category Tabs:**
- Sticky below hero
- Horizontal scroll
- Tab height: 48px
- Active: Bottom border #FF6B35

**Menu Items:**
- Full width cards
- Horizontal layout (image left)
- Image: 80px × 80px
- Price + button right-aligned
- Spacing: 16px vertical

**Sticky Button:**
- Always visible at bottom
- Height: 48px
- Shows current cart total and item count

### Item Addition Modal

**Elements:**
- Item image
- Name - Price (header)
- Description
- Rating
- Quantity selector: [−] qty [+]
- Special instructions text area
- Add to Cart button

### Interactions
- Tap category tab → Scroll to section
- Tap + → Show item modal
- Quantity +/- → Update quantity
- Tap "Add to Cart" → Add to cart, close modal
- Tap back → Return to home

---

## Screen 3: Cart

### Purpose
Review, modify order, view pricing breakdown, and proceed to checkout

### Key Elements

**Header (56px):**
- Left: Back button
- Center: "Cart" title
- Right: Delete all icon

**Restaurant Info:**
- Name: 20px Semi-Bold
- Rating + change option: 12px Regular
- Spacing: 16px bottom

**Cart Items:**
- Horizontal layout (image left)
- Image: 80px × 80px
- Name: 14px Semi-Bold
- Quantity controls: [−] qty [+]
- Price right-aligned: 14px Semi-Bold
- Action links: Remove, Edit
- Height: Min 100px
- Spacing: 16px vertical

**Price Breakdown:**
- Section title: 14px Semi-Bold
- Line items: 12px Regular
- Divider line: 1px #E0E0E0
- Total: 16px Semi-Bold
- Promo: Badge with icon

**CTA Buttons:**
- Primary: "Proceed to Checkout" (48px)
- Secondary: "Continue Shopping" (48px)
- Spacing: 8px between
- Bottom padding: 16px + safe area

### Empty Cart State
- [Empty Icon]
- "Your cart is empty" message
- Suggestion text
- [Start Ordering] button

### Interactions
- Tap +/- → Update quantity
- Tap Remove → Delete item (with confirm)
- Tap Edit → Modify item
- Tap Proceed → Go to checkout
- Tap Continue → Return to restaurant

---

## Screen 4: User Profile

### Purpose
Manage user account, addresses, order history, and app settings

### Key Elements

**Header (56px):**
- Title: "Profile"
- Right: Settings icon

**User Info Card:**
- Profile photo: 80px × 80px, circular
- Name: 20px Semi-Bold
- Email: 14px Regular
- Phone: 14px Regular
- Edit button: Secondary style
- Padding: 16px
- Border: 1px #E0E0E0

**Saved Addresses:**
- Multiple address cards
- Icon: 24px on left
- Label: 14px Semi-Bold
- Address: 12px Regular, #6B6B6B
- Action buttons: [Edit] [Delete]
- Primary badge: "Primary" label
- Height: Min 80px
- [+ Add New Address] button

**Quick Actions Menu:**
- Icon: 24px, #FF6B35
- Label: 14px Regular
- Disclosure: > arrow
- Height: 48px minimum
- Separator: 1px #F5F5F5
- Items:
  - 📋 Order History
  - 🎟️ Coupons & Offers
  - ❤️ Favorite Restaurants
  - 🔔 Notifications
  - 🙋 Help & Support
  - ⚙️ Settings
  - 📋 Terms & Conditions

**Logout Button:**
- Secondary style
- Height: 48px
- Full width
- Bottom positioning

### Order History (Tap menu item)

**Elements:**
- Order number
- Restaurant name
- Date and time
- Total price and item count
- Status badge (Delivered, Pending, etc.)
- Action buttons: [Reorder] [View Details]

### Interactions
- Tap Edit Profile → Open profile edit modal
- Tap address → Edit/delete options
- Tap + Add Address → Address form
- Tap menu items → Navigate to respective screens
- Tap Logout → Confirm logout

---

## Screen 5: Order Tracking (Optional)

### Purpose
View real-time delivery status, track rider, and contact support

### Key Elements

**Header (56px):**
- Left: Back button
- Center: "Order #1001"
- Right: Share button

**Status Timeline:**
- Icon: Left side, 32px, color-coded
- Text: Center, 14px Regular
- Timestamp: Right side, 12px, gray
- Vertical connector line: 1px between items
- Height: 64px minimum per item
- 4 steps: Confirmed → Preparing → Out for Delivery → Delivered

**Status Colors:**
- Active (Green): 🟢 ✓
- In Progress (Yellow): 🟡 ⟳
- Pending (Gray): ⚪

**Delivery Timer:**
- Progress bar: Full width, 4px height
- ETA: Large text, 24px Semi-Bold
- Description: 12px Regular
- Background card: 16px padding

**Rider Info:**
- Photo: 60px × 60px, circular
- Name: 14px Semi-Bold
- Rating: 12px Regular, yellow stars
- Vehicle: 12px Regular
- Plate number: 12px Regular
- Contact buttons: [📞 Call] [💬 Message]

**Map View:**
- Height: 200px
- Embed map with pins
  - Your Location Pin (blue)
  - Rider Location Pin (red)
  - Restaurant Location Pin (orange)
- "View Full Map" button overlay

**Order Summary:**
- Restaurant name: 14px Semi-Bold
- Item list: Each 14px Regular
- Prices: Right-aligned, 14px Regular
- Divider: 1px #E0E0E0
- Breakdown: Subtotal, Delivery, Tax
- Total: 16px Semi-Bold

**Action Buttons:**
- [Rate Order] button
- [Report Issue] button

### Interactions
- Tap status step → Show details
- Tap Call/Message → Open phone/messaging app
- Tap View Full Map → Open full map screen
- Tap Rate Order → Show rating modal
- Tap Report Issue → Show issue form

---

## 📱 Responsive Adjustments

### For 320px - 375px (Mobile Small)
- Reduce padding to 12px
- Reduce section spacing to 20px
- Stack buttons vertically
- Smaller text (reduce by 1-2px)

### For 375px - 428px (Mobile Standard)
- Standard padding: 16px
- Standard spacing: 24px
- Standard text sizes (as specified)

### For 428px+ (Mobile Large)
- Increase padding to 20px
- Increase section spacing to 28px
- Add more whitespace

---

**Next Steps:** Review `04-RESPONSIVE-DESIGN.md` for detailed responsive guidelines.
