# Design Document - Mermaid Diagram Viewer

## Overview

This document describes the architecture and design decisions of the Mermaid Diagram Viewer, a single-page web application for creating and visualizing Mermaid diagrams.

## Architecture Philosophy

The application follows a **monolithic single-file architecture** for maximum portability and ease of deployment. All HTML, CSS, and JavaScript are contained within `index.html`, eliminating build steps and dependencies beyond the Mermaid.js library loaded from CDN.

## Component Structure

### 1. HTML Layout (Lines 1-456)

#### Container Structure
```
.container
├── .header (Lines 407-410)
│   ├── h1: Application title
│   └── p: Tagline
└── .main-content (Lines 412-452)
    ├── .editor-panel (Lines 413-439)
    │   ├── .panel-header
    │   │   ├── .panel-title
    │   │   └── .controls (themes, file ops, render)
    │   └── #editor (textarea)
    ├── #resizer (draggable divider)
    └── .viewer-panel (Lines 443-450)
        ├── .panel-header
        │   ├── .panel-title
        │   └── .controls (download)
        └── #viewer (diagram display)
```

### 2. Styling System (Lines 8-403)

#### Design Tokens
- **Color Scheme**: Gradient-based design with purple/blue tones
- **Light Theme**: White backgrounds with subtle shadows
- **Dark Theme**: Dark gray backgrounds with adjusted contrasts
- **Spacing**: Consistent 20px padding, 15px for headers
- **Border Radius**: 15px for containers, 6px for buttons

#### Theme Architecture
The application implements a dual-theme system:

1. **UI Themes** (Lines 23-107)
   - Light mode (default)
   - Dark mode
   - System preference detection

2. **Diagram Themes** (Lines 206-366)
   - Extensive Mermaid element styling
   - Dark theme optimizations for all diagram types
   - Custom color variables for consistency

#### Responsive Design (Lines 380-397)
- Breakpoint at 768px
- Column layout switches to stacked on mobile
- Touch-friendly controls

### 3. JavaScript Architecture (Lines 457-918)

#### Core Modules

##### 3.1 Initialization (Lines 458-464)
```javascript
mermaid.initialize({
    startOnLoad: false,
    theme: 'default',
    securityLevel: 'loose',
    fontFamily: 'Segoe UI, Tahoma, Geneva, Verdana, sans-serif'
});
```

##### 3.2 File Management System (Lines 476-519)

**File Loading Pipeline:**
1. File input trigger
2. FileReader API processing
3. Content extraction based on file type:
   - `.md`: Extract Mermaid code blocks using regex
   - `.json`: Parse for mermaid/diagram properties
   - `.mmd/.mermaid/.txt`: Direct content usage

**Markdown Extraction Pattern:**
```javascript
/```(?:mermaid|graph|sequenceDiagram|gantt|...)\s*\n([\s\S]*?)\n```/gi
```

##### 3.3 Panel Resizing System (Lines 521-574)

**Mouse/Touch Event Handling:**
- Mousedown/touchstart: Initialize resize
- Mousemove/touchmove: Calculate new width percentage
- Mouseup/touchend: Finalize resize
- Constraints: 20% minimum, 80% maximum width

##### 3.4 Diagram Rendering Engine (Lines 576-592)

**Render Pipeline:**
```javascript
async function renderDiagram() {
    1. Trim input code
    2. Clear viewer
    3. Call mermaid.render()
    4. Insert SVG into viewer
    5. Cache SVG for export
    6. Error handling with user feedback
}
```

**Error Handling:**
- Graceful degradation with error messages
- Styled error display (Lines 367-376)

##### 3.5 Export System (Lines 594-610)

**SVG Download Implementation:**
1. Create Blob from SVG string
2. Generate object URL
3. Create temporary anchor element
4. Trigger download
5. Cleanup (remove element, revoke URL)

##### 3.6 Theme Management (Lines 612-867)

**Diagram Theme Configuration (Lines 612-719):**
- Dynamic Mermaid reinitialization
- Extensive theme variables for dark mode
- Color mappings for all diagram elements

**UI Theme System (Lines 721-746):**
- System preference detection
- LocalStorage could be added for persistence
- Cascading theme application

**Theme Variables Structure:**
```javascript
themeVariables: {
    // Primary colors
    primaryColor, primaryTextColor, primaryBorderColor,
    // Secondary colors
    secondaryColor, secondBorderColor,
    // Tertiary colors
    tertiaryColor, tertiaryTextColor, tertiaryBorderColor,
    // Chart-specific colors (c0-c7, pie1-pie12, state1-state4)
    // Component-specific (actor, signal, class, journey)
}
```

##### 3.7 Event Management (Lines 883-911)

**Event Listeners:**
- Button clicks (render, download, load)
- Theme changes (UI and diagram)
- Input debouncing (500ms delay)
- Keyboard shortcuts (Ctrl/Cmd+Enter, Ctrl/Cmd+S)
- System theme changes (media query listener)

## Data Flow

```
User Input → Editor Textarea → Debounced Input Handler
                ↓
        Render Function → Mermaid.render()
                ↓
        SVG Generation → Viewer Display
                ↓
        [Optional] Export → Blob → Download
```

## Performance Optimizations

1. **Debounced Rendering**: 500ms delay prevents excessive re-renders
2. **Async Rendering**: Non-blocking diagram generation
3. **Single DOM Update**: Replace entire viewer content at once
4. **CDN Loading**: Mermaid.js loaded from CDN for caching
5. **Minimal Dependencies**: No build tools or frameworks

## Security Considerations

- `securityLevel: 'loose'` allows full Mermaid functionality
- No server communication (fully client-side)
- File operations use browser APIs only
- No data persistence beyond session

## Browser APIs Used

- **FileReader API**: File import functionality
- **Blob API**: SVG export
- **URL.createObjectURL/revokeObjectURL**: Download generation
- **matchMedia API**: System theme detection
- **localStorage** (potential): Could store user preferences

## Extensibility Points

1. **Additional Export Formats**: PNG, PDF conversion could be added
2. **Diagram Templates**: Preset diagram examples
3. **Collaborative Features**: WebRTC for real-time sharing
4. **Persistence Layer**: LocalStorage or IndexedDB for saving work
5. **Syntax Highlighting**: CodeMirror or Monaco editor integration
6. **Diagram Validation**: Pre-render syntax checking

## Design Decisions

### Why Single File?
- **Zero Configuration**: No build process required
- **Portability**: Can be hosted anywhere, even file:// protocol
- **Simplicity**: Easy to understand and modify
- **Performance**: No module loading overhead

### Why CDN for Mermaid?
- **Caching**: Users likely have it cached from other sites
- **Updates**: Always get latest stable version
- **Size**: Keeps the HTML file small

### Why Inline Styles/Scripts?
- **Self-Contained**: Everything in one file
- **No CORS Issues**: Works from file system
- **Easy Deployment**: Single file to manage

## Responsive Design Strategy

### Breakpoints
- **Desktop**: > 768px (side-by-side panels)
- **Mobile**: ≤ 768px (stacked panels)

### Touch Interactions
- Resizer supports touch events
- Buttons sized for touch targets (min 44px)
- Appropriate spacing for mobile use

## Accessibility Considerations

- Semantic HTML structure
- Keyboard navigation support
- High contrast themes
- Resizable text (em/rem units where appropriate)
- Error messages clearly visible

## Future Enhancements

1. **PWA Support**: Add service worker for offline use
2. **Multi-Tab Editing**: Support multiple diagrams
3. **Diagram History**: Undo/redo functionality
4. **Sharing**: Generate shareable links with encoded diagrams
5. **Advanced Themes**: User-customizable color schemes
6. **Performance Monitoring**: Render time analytics
7. **Accessibility**: Screen reader improvements, ARIA labels

## Conclusion

The Mermaid Diagram Viewer demonstrates that complex functionality can be delivered through simple, maintainable architecture. The single-file approach prioritizes user convenience and deployment simplicity while maintaining professional features and user experience.