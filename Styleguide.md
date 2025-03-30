# STYLEGUIDE.md - CSS Conventions

## 1. General Guidelines
- Use **BEM (Block Element Modifier)** naming convention for class names.
- Maintain a **consistent indentation** of 2 spaces.
- Use **lowercase letters** and hyphens (`-`) for class names.
- Avoid using `!important` unless absolutely necessary.
- Ensure **cross-browser compatibility** using appropriate prefixes where needed.
- Use **flexbox and grid** for layout structuring.

## 2. File Structure
- `main.css` → Global styles
- `components.css` → Reusable UI components
- `forms.css` → Form-specific styles
- `typography.css` → Fonts and text styles
- `theme.css` → Light/Dark mode styles

## 3. Colors & Typography
- Define colors in `:root` for easy theme management.
```css
:root {
  --primary-color: #007bff;
  --secondary-color: #6c757d;
  --background-color: #f8f9fa;
  --text-color: #212529;
}
```
- Use `rem` and `em` instead of `px` for scalability.
- Maintain consistent font sizing using a base size of `16px`.

## 4. Responsive Design
- Use **media queries** for different screen sizes.
```css
@media (max-width: 768px) {
  .container {
    width: 100%;
    padding: 10px;
  }
}
```
- Prefer **relative units** (`%, em, vw, vh`) over fixed units (`px`).
- Ensure proper touch-target sizes for buttons and inputs.

## 5. Dark Mode Support
- Implement a `.dark-mode` class with alternative colors.
```css
.dark-mode {
  --background-color: #121212;
  --text-color: #ffffff;
}
```
- Add a toggle button for users to switch themes.

## 6. Buttons & Forms
- Use consistent button styles with hover and active states.
```css
button {
  background-color: var(--primary-color);
  color: white;
  border: none;
  padding: 10px 15px;
  cursor: pointer;
  transition: 0.3s;
}
button:hover {
  background-color: darken(var(--primary-color), 10%);
}
```
- Forms should have clear spacing, labels, and validation styles.

## 7. Accessibility
- Ensure **high contrast** between text and background.
- Use `aria-label` attributes where needed for screen readers.
- Maintain proper focus states for keyboard navigation.

## 8. Animation & Effects
- Keep animations subtle, using `ease-in-out` timing.
- Prefer `transform` and `opacity` over `height`/`width` for smoother transitions.
```css
.fade-in {
  opacity: 0;
  transition: opacity 0.5s ease-in-out;
}
.fade-in.show {
  opacity: 1;
}
```

---
Following these conventions ensures a **consistent, maintainable, and scalable** CSS structure for your project.

