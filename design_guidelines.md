# Design Guidelines: Budget Generator Application

## Design Approach
**System Selected:** Material Design-inspired approach with enhanced clarity for business productivity tools.

**Rationale:** This is a utility-focused application for service professionals generating repair quotations. Clarity, efficiency, and data organization are paramount. The interface must support rapid data entry, clear pricing displays, and professional output suitable for client presentations.

## Typography System
- **Primary Font:** Inter or Roboto (Google Fonts)
- **Headers:** Font weight 600-700
  - H1: text-2xl (configuration titles)
  - H2: text-xl (section headers)
  - H3: text-lg (subsection labels)
- **Body:** Font weight 400, text-sm to text-base
- **Data/Numbers:** Font weight 500, tabular-nums for price alignment
- **Labels:** Font weight 500, text-sm, uppercase tracking for form labels

## Layout & Spacing System
**Spacing Primitives:** Use Tailwind units of 2, 4, 6, and 8 consistently
- Component padding: p-4 to p-6
- Section spacing: gap-4 to gap-6
- Modal/panel padding: p-6
- Form field spacing: space-y-4
- Button padding: px-4 py-2 or px-6 py-3

**Container Strategy:**
- Main content: max-w-6xl mx-auto
- Modals/panels: max-w-4xl
- Form sections: Full width with internal grid structure

## Component Library

### Navigation & Layout
- **Main Layout:** Sidebar navigation (if needed) or top navigation bar
- **Header:** Fixed top bar with app title, active case number, and settings access
- **Tabs:** Underlined active state for switching between "Presupuesto," "Historial," and "Configuración"

### Forms & Inputs
- **Text Inputs:** Border with focus ring, rounded corners (rounded-md), clear labels above
- **Select Dropdowns:** Consistent styling with inputs, chevron icon indicator
- **Number Inputs:** Right-aligned for prices, currency symbol prefix ($)
- **Date Pickers:** Native or calendar widget with clear formatting
- **Validation:** Red border + helper text below field for errors, green checkmark for success

### Data Display
- **Tables:** Striped rows for readability, sticky headers, hover state on rows
  - Headers: bg-gray-100, font-semibold, text-sm
  - Cells: px-4 py-3, border-b
  - Actions column: Right-aligned with icon buttons
- **Cards:** Rounded borders (rounded-lg), shadow-sm, p-4 for grouped information
- **Price Display:** Large, prominent typography with currency symbol, clear breakdown of subtotal/IVA/total
- **Lists:** Clean spacing between items, divider lines, icons for item types

### Interactive Elements
- **Primary Buttons:** Filled background, medium rounded corners (rounded-md), clear hover/active states
- **Secondary Buttons:** Outlined style or ghost style for less prominent actions
- **Icon Buttons:** Circular or square, minimal padding, for table actions (edit, delete)
- **Add Button:** Prominent with + icon, positioned logically near relevant sections
- **Delete Actions:** Red accent, with confirmation modal

### Configuration Panel
- **Structure:** Modal overlay or dedicated page with clear sections
- **Sections:**
  1. Gestión de Base de Datos (tabbed: Modelos/Fallas/Componentes)
  2. Configuración de Precios de Servicios (editable list)
  3. Importar/Exportar (file upload + download buttons)
- **Layout:** Two-column layout where appropriate (form on left, preview/list on right)
- **Feedback:** Clear success/error notifications after save operations

### History Section
- **Layout:** Full-width table with search/filter bar above
- **Filters:** Date range picker, client search, case number search
- **Columns:** Caso, Cliente, Fecha, Total, Acciones (Ver/Imprimir/Eliminar)
- **Pagination:** Bottom pagination controls if needed
- **Empty State:** Centered message with illustration/icon when no history exists

### Modals & Overlays
- **Background:** Semi-transparent dark overlay (bg-black bg-opacity-50)
- **Panel:** White background, rounded-lg, shadow-xl, max-height with scroll
- **Close Button:** Top-right corner, clear X icon
- **Actions:** Bottom-aligned button row (Cancel + Confirm)

### Notifications/Alerts
- **Toast Style:** Fixed top-right corner, slide-in animation
- **Types:** Success (green), Error (red), Info (blue)
- **Duration:** Auto-dismiss after 3-4 seconds with manual close option
- **Content:** Icon + message + close button

## Print Layout
- **Quotation Output:** Clean, professional PDF-ready layout
- **Header:** Business logo placeholder, contact info
- **Client Info Section:** Clearly labeled fields in grid
- **Parts Table:** Clear columns (Descripción, Cantidad, Precio Unit., Subtotal)
- **Services Section:** Separate from parts with clear categorization
- **Totals:** Right-aligned, bold, hierarchical (Subtotal → IVA → Total)
- **Footer:** Terms, signature line, date

## Visual Hierarchy
- Use subtle elevation (shadows) to distinguish interactive panels from background
- Clear visual separation between sections with divider lines or whitespace
- Price information should be most prominent in quotation view
- Form labels clearly associated with their inputs
- Action buttons visually distinct from navigation

## Responsive Considerations
- Desktop-first design (primary use case)
- Tablet: Maintain full functionality with adjusted layouts
- Mobile: Stack columns, full-width tables with horizontal scroll if needed

No color specifications provided - focus on structural hierarchy, spacing, and component organization.