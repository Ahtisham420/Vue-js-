# Ninja Forensics - Front-End Developer Assessment

A professional Vue.js application built for the Stage 2 Front-End Developer Assessment, featuring a modern dashboard and multi-step form with responsive design and professional UI/UX.

## 🚀 Features

### Dashboard Page
- **Collapsible Sidebar**: Professional sidebar with overlay behavior and smooth animations
- **Responsive Design**: Optimized for desktop, tablet, and mobile devices
- **Summary Cards**: Clean, modern cards displaying key metrics with hover effects
- **Quick Menu**: Interactive buttons for common actions with professional styling
- **Navigation**: Seamless navigation between Dashboard and Add Record pages

### Add Record Multi-Step Form
- **Step 1**: Create New Record - Basic customer information collection
- **Step 2**: Judicial Case References - Legal and case-specific details
- **Step 3**: Seals and Sample Entry - Evidence and sample management
- **Progress Indicator**: Visual progress tracking with numbered steps
- **Form Validation**: Professional form inputs with focus states and transitions
- **Responsive Layout**: Adaptive grid system for optimal viewing on all devices

### Professional Design Elements
- **Modern UI**: Clean, professional interface with consistent spacing and typography
- **Smooth Animations**: Subtle transitions and hover effects for enhanced UX
- **Accessibility**: Proper focus states, keyboard navigation, and screen reader support
- **Custom Scrollbars**: Professional scrollbar styling for better visual consistency
- **Responsive Typography**: Text that scales appropriately across different screen sizes

## 🛠 Technology Stack

- **Vue.js 3.5.18**: Modern reactive framework for building user interfaces
- **Tailwind CSS 3.4.17**: Utility-first CSS framework for rapid UI development
- **Vite 4.5.14**: Fast build tool and development server
- **HTML5**: Semantic markup for better accessibility and SEO
- **CSS3**: Custom styles for enhanced visual polish and animations

## 📁 Project Structure

```
ninja-forensics-assessment/
├── src/
│   ├── components/
│   │   ├── Dashboard.vue          # Dashboard page with sidebar and summary cards
│   │   └── AddRecord.vue          # Multi-step form component
│   ├── App.vue                    # Main application component
│   ├── main.js                    # Vue application entry point
│   └── style.css                  # Global styles and custom utilities
├── public/
├── index.html                     # HTML entry point
├── package.json                   # Project dependencies and scripts
├── vite.config.js                 # Vite build configuration
├── tailwind.config.js             # Tailwind CSS configuration
├── postcss.config.js              # PostCSS configuration
└── README.md                      # Project documentation
```

## 🎨 Design Features

### Responsive Design
- **Mobile-First**: Optimized for mobile devices with progressive enhancement
- **Breakpoint System**: Uses Tailwind's responsive breakpoints (sm, md, lg, xl)
- **Flexible Grid**: Adaptive grid layouts that work on all screen sizes
- **Touch-Friendly**: Proper touch targets and spacing for mobile interaction

### Professional Styling
- **Color Palette**: Consistent blue and gray color scheme for professional appearance
- **Typography**: Clean, readable fonts with proper hierarchy
- **Spacing**: Consistent spacing system using Tailwind's spacing scale
- **Shadows**: Subtle shadows for depth and visual hierarchy
- **Transitions**: Smooth animations for better user experience

### Interactive Elements
- **Hover Effects**: Subtle hover states for buttons and cards
- **Focus States**: Clear focus indicators for accessibility
- **Loading States**: Smooth transitions between form steps
- **Form Validation**: Visual feedback for form inputs

## 🚀 Getting Started

### Prerequisites
- Node.js (version 14 or higher)
- npm or yarn package manager

### Installation

1. **Clone or download the project**
   ```bash
   # If using git
   git clone <repository-url>
   cd ninja-forensics-assessment
   
   # Or extract the ZIP file and navigate to the folder
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:3000` to view the application

### Build for Production

```bash
npm run build
```

The built files will be in the `dist/` directory.

## 📱 Responsive Breakpoints

The application is optimized for the following screen sizes:

- **Mobile**: 320px - 640px (default)
- **Small**: 640px - 768px (sm:)
- **Medium**: 768px - 1024px (md:)
- **Large**: 1024px - 1280px (lg:)
- **Extra Large**: 1280px+ (xl:)

## 🎯 Key Implementation Details

### Sidebar Navigation
- **Fixed Positioning**: Sidebar overlays content when expanded
- **Z-Index Management**: Proper layering for overlay behavior
- **Smooth Transitions**: 300ms transitions for expand/collapse
- **Responsive Behavior**: Adapts to mobile screens

### Form Design
- **Multi-Step Logic**: Vue.js reactive data management
- **Grid Layout**: Responsive grid system for form fields
- **Input Styling**: Professional form inputs with focus states
- **Validation Ready**: Structure supports form validation

### Component Architecture
- **Reusable Components**: Modular Vue components
- **Props & Events**: Clean communication between components
- **State Management**: Local component state with reactive data
- **Event Handling**: Proper event emission and handling

## 🎨 Custom CSS Classes

The application includes custom CSS classes for consistent styling:

- `.btn-primary` - Primary button styling
- `.btn-secondary` - Secondary button styling
- `.form-input` - Standard form input styling
- `.sidebar-item` - Sidebar navigation item styling
- `.card-shadow` - Professional card shadow
- `.grid-responsive` - Responsive grid layout
- `.section-spacing` - Consistent section spacing
- `.content-spacing` - Standard content padding

## 🔧 Development Notes

### Browser Support
- Modern browsers (Chrome, Firefox, Safari, Edge)
- Mobile browsers (iOS Safari, Chrome Mobile)
- Responsive design tested across devices

### Performance
- Optimized bundle size with Vite
- Efficient CSS with Tailwind's purge
- Smooth animations with CSS transitions
- Minimal JavaScript for better performance

### Accessibility
- Semantic HTML structure
- Proper ARIA labels and roles
- Keyboard navigation support
- Focus management
- Screen reader compatibility

## 📄 License

This project is created for the Ninja Forensics Front-End Developer Assessment.

## 📧 Submission

This project meets all the requirements specified in the assessment:
- ✅ Vue.js implementation
- ✅ Tailwind CSS styling
- ✅ HTML5 semantic markup
- ✅ Responsive design
- ✅ Professional layout and styling
- ✅ Component-based architecture
- ✅ Clean folder structure
- ✅ No external dependencies beyond specified stack

The application is ready for submission and demonstrates professional front-end development skills with modern web technologies. 
