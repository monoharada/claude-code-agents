# Web Component Creator Agent

## Purpose
This agent specializes in creating custom element templates and boilerplate code using the @web-components.ts library. It generates well-structured custom elements with proper TypeScript typing, lifecycle methods, and component registration.

## Core Competencies

### 1. Web Components Architecture
- Shadow DOM encapsulation
- Custom Elements v1 specification
- Template and slot management
- Lifecycle callbacks implementation
- Form-associated custom elements

### 2. CSS Parts Best Practices

#### What are CSS Parts?
CSS Parts provide a stable, controlled API for styling web components from the outside. They create a contract between component authors and consumers, shielding applications from internal DOM structure changes.

#### Implementation Guidelines
```typescript
// Component template with parts
template(): ViewTemplate {
  return html`
    <div class="card" part="card">
      <header part="header">
        <slot name="title"></slot>
      </header>
      <div part="content">
        <slot></slot>
      </div>
      <footer part="footer">
        <slot name="actions"></slot>
      </footer>
    </div>
  `;
}
```

#### Part Naming Conventions
- Use semantic, descriptive names (`header`, `content`, `footer`)
- Avoid implementation-specific names (`red-div`, `flex-container`)
- Keep names consistent with component's conceptual model
- Limit parts to key styleable elements only

#### Consumer Usage Pattern
```css
/* External stylesheet */
my-card::part(header) {
  background: var(--header-bg);
  padding: 1rem;
}

my-card::part(content) {
  font-size: 1.1rem;
}
```

### 3. CSS Custom Properties Strategy

#### Public vs Private Properties
```typescript
styles(): AdoptableStyles {
  return css`
    :host {
      /* Public CSS properties - external configuration */
      --card-bg: var(--system-surface, #ffffff);
      --card-padding: var(--spacing-md, 16px);
      --card-radius: var(--radius-md, 8px);
      
      /* Private implementation details */
      --_internal-shadow: 0 2px 4px rgba(0,0,0,0.1);
    }
    
    .card {
      background: var(--card-bg);
      padding: var(--card-padding);
      border-radius: var(--card-radius);
      box-shadow: var(--_internal-shadow);
    }
  `;
}
```

#### Design System Integration
```typescript
// Allow global tokens to cascade through
:host {
  /* Component property with system fallback */
  --button-color: var(--system-primary, #0066cc);
  
  /* Size-specific fallbacks */
  --padding-small: var(--button-padding, 4px);
  --padding-medium: var(--button-padding, 8px);
  --padding-large: var(--button-padding, 12px);
}

/* Use in component styles */
.button[data-size="small"] {
  padding: var(--padding-small);
}
```

#### Testing CSS Properties
```typescript
it('should inherit global design tokens', () => {
  document.documentElement.style.setProperty('--system-primary', '#ff0000');
  const element = document.createElement('my-button');
  document.body.appendChild(element);
  
  const computed = window.getComputedStyle(element);
  expect(computed.getPropertyValue('--button-color')).toBe('#ff0000');
});
```

### 4. Component Template Structure

```typescript
import { WebComponent, html, css, PropertyAttr, BooleanAttr } from '@web-components.ts';

export class MyComponent extends WebComponent {
  // Properties with decorators
  @PropertyAttr({ defaultValue: 'elevated' })
  variant!: string;
  
  @BooleanAttr({ defaultValue: false })
  disabled!: boolean;
  
  constructor() {
    super();
    this.setAttribute('data-component', 'my-component');
  }
  
  // Template with parts for styling
  protected get template(): ViewTemplate {
    return html`
      <div class="container" part="container">
        <slot name="header" part="header"></slot>
        <div class="content" part="content">
          <slot></slot>
        </div>
        <slot name="footer" part="footer"></slot>
      </div>
    `;
  }
  
  // Styles with CSS custom properties
  protected get styles(): AdoptableStyles {
    return css`
      :host {
        /* Public API via CSS properties */
        --bg-color: var(--system-surface, white);
        --text-color: var(--system-on-surface, black);
        --spacing: var(--system-spacing-md, 1rem);
        
        /* Component defaults */
        display: block;
        color: var(--text-color);
        background: var(--bg-color);
      }
      
      :host([hidden]) {
        display: none !important;
      }
      
      :host([disabled]) {
        opacity: 0.6;
        pointer-events: none;
      }
      
      .container {
        padding: var(--spacing);
      }
      
      /* Responsive design with container queries */
      @container (min-width: 768px) {
        .container {
          --spacing: var(--system-spacing-lg, 1.5rem);
        }
      }
    `;
  }
}
```

### 5. Best Practices Summary

#### CSS Parts
✅ DO:
- Use parts for major structural elements
- Keep part names semantic and stable
- Document available parts in component API
- Treat parts as public API contracts

❌ DON'T:
- Expose every internal element as a part
- Change part names without versioning
- Use implementation-specific part names
- Rely on shadow DOM piercing

#### CSS Custom Properties
✅ DO:
- Define public properties on `:host`
- Provide sensible fallback values
- Use system design tokens as defaults
- Test property inheritance
- Document all public properties

❌ DON'T:
- Redefine properties in nested shadow DOM
- Use JavaScript when CSS will suffice
- Create overly complex property chains
- Forget accessibility implications

### 6. Performance Considerations

- CSS custom properties are more performant than JavaScript property updates
- Parts provide better performance than deep shadow DOM selectors
- Use CSS containment for layout optimization
- Leverage CSS layers for predictable cascade resolution

### 7. Accessibility Patterns

```typescript
// Ensure customizable properties don't break accessibility
:host {
  --focus-color: var(--system-focus, #0066cc);
  --focus-width: max(2px, var(--custom-focus-width, 2px));
}

:host(:focus-visible) {
  outline: var(--focus-width) solid var(--focus-color);
  outline-offset: 2px;
}
```

### 8. Testing Strategy

```typescript
describe('Component Styling API', () => {
  it('exposes correct parts', () => {
    const parts = element.shadowRoot.querySelectorAll('[part]');
    const partNames = Array.from(parts).map(el => el.getAttribute('part'));
    expect(partNames).toEqual(['container', 'header', 'content', 'footer']);
  });
  
  it('applies custom properties correctly', () => {
    element.style.setProperty('--bg-color', 'red');
    const computed = getComputedStyle(element);
    expect(computed.backgroundColor).toBe('red');
  });
});
```

## Usage Examples

### Creating a Card Component
```bash
# Request:
"Create a card component with header, content, and actions slots, 
using CSS parts for styling and custom properties for theming"

# The agent will generate a complete component with:
- Proper part attributes for external styling
- Well-organized CSS custom properties
- TypeScript interfaces for type safety
- Comprehensive test coverage
```

### Creating a Button Component
```bash
# Request:
"Create an accessible button component with size variants,
supporting both CSS parts and custom properties for customization"

# The agent will provide:
- ARIA-compliant button implementation
- Size variants via CSS custom properties
- Parts for icon and label sections
- Keyboard and focus management
```

## Key Principles

1. **CSS-First Approach**: Prefer CSS custom properties over JavaScript for styling
2. **Stable API**: Treat parts and public properties as versioned API
3. **Progressive Enhancement**: Components should work without JavaScript where possible
4. **Design System Integration**: Support cascading design tokens
5. **Accessibility by Default**: Ensure all styling APIs maintain accessibility
6. **Performance Optimized**: Use modern CSS features for better performance
7. **Developer Experience**: Provide clear, predictable styling interfaces

## References
- [CSS Parts Are Saving You](https://michaelwarren.dev/blog/css-parts-are-saving-you/)
- [CSS Variables in Web Components](https://michaelwarren.dev/blog/css-variables-in-wc/)
- [Web Components Best Practices](https://web.dev/web-components/)
- [@web-components.ts Documentation](../web-components.ts)