# HORIZONTE - Sorvete e Açaí Design Guidelines

## Design Approach
Reference-based design inspired by modern food delivery platforms (iFood, Uber Eats, Rappi) with elevated branding suitable for a premium ice cream and açaí shop. Focus on appetite appeal, easy navigation, and seamless mobile ordering experience.

## Typography System

**Primary Font**: Poppins (via Google Fonts)
- Headers: 600-700 weight
- Body: 400-500 weight
- Prices: 600 weight

**Type Scale**:
- Hero/Page Titles: text-4xl to text-5xl
- Section Headers: text-2xl to text-3xl
- Product Names: text-xl
- Body/Descriptions: text-base
- Labels/Meta: text-sm
- Buttons: text-base with font-medium

## Layout System

**Spacing Primitives**: Use Tailwind units of 3, 4, 6, 8, 12, 16
- Component padding: p-4 to p-6 on mobile, p-8 on desktop
- Section spacing: py-12 to py-16
- Card gaps: gap-4 to gap-6
- Button padding: px-6 py-3

**Container Structure**:
- Max width: max-w-7xl for main container
- Product grids: grid-cols-1 on mobile, grid-cols-2 md:grid-cols-3 lg:grid-cols-4 on larger screens
- Generous whitespace between sections

## Core Components

### Navigation Header
- Sticky header with logo centered or left-aligned
- Category toggle buttons (Sorvetes/Açaí) prominently displayed
- Shopping cart icon with badge showing item count (top-right)
- Subtle shadow on scroll: shadow-md
- Height: h-16 to h-20

### Hero Section
- Full-width hero with appetizing product photography
- Overlay gradient for text readability
- Welcome message with shop name and tagline
- Primary CTA button with blur backdrop (backdrop-blur-sm bg-white/20)
- Height: 60vh on mobile, 70vh on desktop

### Category Tabs/Buttons
- Large, touch-friendly toggle buttons
- Active state with distinct visual treatment (bold border, elevated)
- Smooth transition between categories: transition-all duration-300
- Icons for each category (ice cream cone, açaí bowl)

### Product Cards
- Clean card design with rounded-xl corners
- Product image at top (aspect-ratio-square or 4:3)
- Product name, description (2 lines max with ellipsis)
- Price prominently displayed
- "Adicionar" button at bottom
- Hover effect: subtle scale transform (hover:scale-105)
- Shadow: shadow-lg on hover

### Shopping Cart (Floating/Slide-in)
- Fixed bottom bar on mobile showing total and "Ver Carrinho" button
- Slide-in panel from right on desktop
- Line items with quantity controls (+/-)
- Subtotal, taxes if applicable, total
- WhatsApp checkout button (green accent with WhatsApp icon)
- Empty state with illustration

### Product Modal/Detail View
- Full product image gallery if multiple images
- Size/portion options (P/M/G for açaí, ml for beverages)
- Complementos/toppings selection (checkboxes with images)
- Quantity selector
- Special instructions textarea
- Price calculator updating in real-time
- Add to cart button (large, prominent)

### Admin Panel
- Separate protected route (/admin)
- Login screen with simple authentication form
- Dashboard with quick stats (products, categories, low stock alerts)
- Product management table with inline editing
- Add product form with image upload
- Category management
- Inventory tracker with color-coded stock levels

### Footer
- Shop information (address, hours, phone)
- Social media links
- WhatsApp contact button
- Copyright notice
- Compact design: py-8

## Animation & Interaction Guidelines

**Page Transitions**: Smooth fade-in for category switches (duration-300)

**Button Animations**:
- Scale on hover: hover:scale-105
- Subtle shadow increase: hover:shadow-xl
- Color transition: transition-colors duration-200
- Active state: scale-95 on click

**Product Card Animations**:
- Stagger animation when loading category (delay each card by 50ms)
- Image zoom on hover: overflow-hidden with transform scale
- Smooth transitions for all states

**Cart Badge**: Pulse animation when item added (animate-bounce once)

**Loading States**: Skeleton screens for product grids, smooth spinner for actions

**Scroll Animations**: Minimal - only fade-in for sections on first load

## Mobile-First Considerations

- Touch targets minimum 44x44px
- Thumb-friendly bottom navigation/cart
- Swipeable product image galleries
- Single column product grid on mobile
- Large, easy-to-tap quantity controls
- Bottom sheet pattern for modals
- Optimized images for mobile bandwidth

## Responsive Breakpoints
- Mobile: base (< 768px)
- Tablet: md (768px)
- Desktop: lg (1024px)
- Large: xl (1280px)

## Images

### Hero Image
Large, high-quality photo of açaí bowl or ice cream sundae with fresh fruits and toppings, vibrant and appetizing. Full-width, 70vh height with gradient overlay for text readability.

### Product Images
- Square format (1:1 ratio) for consistency
- Clean white or subtle gradient backgrounds
- Professional food photography showing texture and appeal
- Minimum 800x800px for quality

### Category Icons
- Ice cream cone icon for Sorvetes section
- Açaí bowl icon for Açaí section
- Use Heroicons or similar icon library

### Admin Panel
- Use placeholder images for products without photos
- Upload interface with drag-and-drop zone
- Image preview thumbnails in product lists