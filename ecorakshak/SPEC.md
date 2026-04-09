# ECO-RAKSHAK - Specification Document

## 1. Concept & Vision

ECO-RAKSHAK is an eco-conscious waste management platform that empowers citizens to properly categorize, dispose, and report waste while earning rewards. The experience feels like a premium sustainability app—clean, trustworthy, and motivating. Every interaction reinforces positive environmental behavior through gamification and clear guidance.

## 2. Design Language

### Aesthetic Direction
Modern luxury eco-app meets government utility portal—professional yet approachable. Think Stripe's clarity combined with eco-brand warmth.

### Color Palette
- Primary Green: `#10B981` (Emerald)
- Dark Green: `#059669` (For headers/accents)
- Light Green: `#D1FAE5` (Backgrounds)
- Background: `#F0FDF4` (Mint cream)
- Dark Mode BG: `#1F2937`
- White: `#FFFFFF`
- Text Dark: `#1F2937`
- Text Light: `#6B7280`
- Warning: `#F59E0B`
- Danger: `#EF4444`
- Success: `#10B981`

### Typography
- Headings: 'Poppins', sans-serif (600, 700 weights)
- Body: 'Inter', sans-serif (400, 500 weights)
- Monospace (scores): 'JetBrains Mono', monospace

### Spatial System
- Card padding: 24px
- Section gaps: 32px
- Border radius: 16px (cards), 12px (buttons), 8px (inputs)
- Shadows: `0 4px 20px rgba(16, 185, 129, 0.15)`

### Motion Philosophy
- Page transitions: slide + fade, 400ms ease-out
- Hover effects: scale 1.02, 200ms
- Button clicks: scale 0.98, 100ms
- Loading states: pulse animation
- Staggered list reveals: 50ms delay per item

### Visual Assets
- Icons: Font Awesome 6
- Illustrations: Custom SVG eco-icons
- Map: Google Maps embed
- Video: YouTube iframe

## 3. Layout & Structure

### Pages/Views
1. **Login Screen** - Full-screen centered card with gradient background
2. **Dashboard** - Card grid layout with sidebar navigation
3. **Scan Waste** - Split view (upload left, results right)
4. **Complaint System** - Form card with map preview
5. **Chatbot** - Floating chat bubble, expands to full panel
6. **Reuse Ideas** - Masonry-style cards with video section
7. **Recycling Centers** - Map embed with location cards
8. **Leaderboard** - Ranked list with medals for top 3
9. **Settings** - Theme toggle, language selector

### Responsive Strategy
- Desktop: 3-column grid, sidebar visible
- Tablet: 2-column grid, collapsible sidebar
- Mobile: Single column, bottom navigation bar

## 4. Features & Interactions

### Login System
- Username/password fields with floating labels
- Show/hide password toggle
- "Remember me" checkbox
- Animated transition to dashboard (card flips/scales)
- Demo credentials: any non-empty input works

### Dashboard
- Greeting: "Welcome back, [Name] 🌿" with time-based message
- Eco Score: Large animated counter (0-1000)
- Stats cards: Waste Reduced (kg), Reports, CO2 Saved (kg)
- Weekly goal progress bar (animated fill)
- Quick action buttons grid

### Scan Waste (AI Simulation)
- Drag-and-drop or click upload zone
- Image preview with loading spinner
- Simulated AI detection (random after 2s delay):
  - Categories: Dry/Wet/Hazardous
  - Materials: Plastic/Paper/Metal/Organic/Glass/E-Waste
- Results show:
  - Category badge with icon
  - Disposal method (Recycle/Reuse/Dispose)
  - Reuse tips (2-3 bullet points)
  - Harmful warning if hazardous (red alert box)
- Score increment animation (+10 to +30 points)

### Smart Complaint System
- Image upload for garbage photo
- Simulated GPS location (random Mumbai address)
- Complaint type dropdown
- Description textarea
- Submit shows success modal
- Status tracker with 3 stages (visual progress)

### AI Chatbot
- Floating button (bottom-right) with pulse animation
- Chat panel slides up
- Pre-set quick reply buttons
- Responses for: disposal methods, eco tips, reuse ideas
- Typing indicator animation

### Reuse Ideas
- Category filter tabs
- Cards with image, title, difficulty badge
- Expandable instructions
- YouTube video section (embedded)

### Recycling Centers
- Google Maps iframe (Mumbai area)
- List of 5 mock centers with:
  - Name, address, hours
  - Materials accepted badges
  - Distance (mocked)

### Eco Score & Gamification
- Score display with rank badge
- Level progress (Beginner → Champion)
- Leaderboard "Clean City Heroes":
  - Top 10 users with avatars, names, scores
  - Current user highlighted if in top 10
  - Weekly/monthly toggle

### Language Support
- Dropdown in header
- Simulated translations (EN/HI/MR)
- Affects greeting and static labels

### Theme Options
- Toggle switch in header
- Green Theme / Dark Mode
- Persisted to localStorage

## 5. Component Inventory

### Login Card
- States: default, loading, error
- Gradient background, centered
- Logo at top, form fields, submit button

### Stat Card
- Icon, value (animated), label
- Hover: slight lift shadow

### Progress Bar
- Animated fill on load
- Percentage label

### Upload Zone
- Dashed border, icon, text
- States: empty, hover, uploading, uploaded

### Result Card
- Category badge, disposal method, tips
- Hazardous variant: red border, warning icon

### Complaint Form
- Multi-step with progress indicator
- Success modal on submit

### Chat Bubble
- Expandable panel
- Message list, input field, send button
- Quick reply chips

### Leaderboard Row
- Rank number, avatar, name, score
- Top 3 have medal colors

### Nav Item
- Icon + label
- Active state: green background, bold

## 6. Technical Approach

- Single HTML file with embedded CSS and JS
- No framework—vanilla JavaScript
- CSS custom properties for theming
- LocalStorage for: theme, language, score, username
- Simulated data for AI results and complaints
- Google Fonts loaded via CDN
- Font Awesome via CDN
