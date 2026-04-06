# UX & Accessibility

This section outlines the strategic decisions regarding software ergonomics, user experience (UX), and accessibility (A11y) implemented in the Aether frontend. The goal was to create a secure, desktop-native chat application that is intuitive, efficient, and inclusive for all users.

## UI Mockups

### Login
<img width="843" height="541" alt="Mock_Login" src="https://github.com/user-attachments/assets/b9d12573-1080-4ccb-ad6a-d5aa35247704" />

### Chat Window
<img width="842" height="541" alt="Mock_UI" src="https://github.com/user-attachments/assets/87e542c2-9146-401e-bef9-7bc85b011609" />

### Menu 
<img width="843" height="541" alt="Mock_Menu" src="https://github.com/user-attachments/assets/4bf881ad-bdcd-42cc-b9ca-b4b0e0b5b7e2" />

### New Chat
<img width="843" height="541" alt="Mock_new_Chat(1)" src="https://github.com/user-attachments/assets/a4bf48eb-519c-4687-bb2d-f06f290f3c31" />



## Software Ergonomics & User Experience (UX)

The user interface was designed with a focus on cognitive ease and established mental models for chat applications. By leveraging SvelteKit's reactivity, the UI feels fast and seamless.

* **Familiar Layout paradigm:** The application uses a classic split-pane design. The left sidebar handles navigation and contact management, while the right pane holds the active conversation. This prevents users from getting lost in nested menus.
* **Contextual Actions:** Instead of cluttered toolbars, contextual actions are placed exactly where they are needed. For example, message-specific actions (like deleting a message) are hidden behind a subtle toggle (`▾`) that only appears on hover, keeping the UI clean but accessible.
* **Clear System Feedback:** The system constantly communicates its state. Messages display read/receipt statuses (e.g., ✔ vs ☐), and empty states (like the `EmptyChatWindow`) provide clear onboarding instructions ("Select a chat from the sidebar or start a new one") rather than presenting a confusing blank screen.
* **Desktop Ergonomics:** The application respects desktop user habits. The input area auto-resizes based on content, and sending a message is mapped to the `Enter` key, while `Shift+Enter` intuitively creates a new line.

## Styleguide (Colors & Typography)

The visual identity of Aether is built on a high-contrast, modern aesthetic that clearly differentiates between the user and their contacts.

### Color Palette
The application utilizes CSS variables to enforce a strict and consistent color palette across all components:
* **Primary Accent (`--color-primary` | Vibrant Orange `#fd6541`):** Used for the user's outgoing message bubbles, active states, and primary call-to-action buttons. It draws attention to the user's direct input.
* **Secondary Base (`--color-secondary` | Dark Teal `#124050`):** Used for incoming contact messages and the application headers. It provides a calm, grounded anchor for the UI.
* **Backgrounds (`--color-bg-panel` | Light Grey `#e5e7eb`):** A neutral light grey background that ensures the brightly colored message bubbles stand out.
* **Text (`--color-text-light` & `--color-text-dark`):** Strictly defined to ensure readability against their respective background colors.

### Typography
* **Fonts:** The application utilizes a highly legible sans-serif font stack (e.g., system-ui, Inter, or Roboto). Sans-serif fonts render cleanly on desktop monitors, reducing eye strain during long reading sessions.
* **Hierarchy:** Font sizes are strictly hierarchical. Headers (`<h3>`) establish clear boundaries, while secondary information like message timestamps and empty-state subtexts use a smaller size and a muted color (`--color-text-muted`) to establish visual priority without cluttering the view.

## Accessibility

Ensuring the application is usable by individuals with disabilities was a core requirement. The frontend implements the following WCAG (Web Content Accessibility Guidelines) best practices:

### Color Contrast Checks
The color palette was explicitly chosen to pass WCAG AA/AAA contrast ratios. 
* The white text (`--color-text-light`) placed on top of both the primary orange (`#fd6541`) and secondary teal (`#124050`) message bubbles ensures high legibility for users with visual impairments or color blindness. 
* Critical interactive elements never rely on color alone to convey meaning (e.g., message status uses distinct symbols like ✔ and ☐ alongside color).

### Screen Reader Support & Semantic HTML
* **Semantic Structure:** The application avoids using generic `<div>` tags for interactive elements. All clickable actions use standard `<button>` tags, and input fields are explicitly linked to `<label>` elements (e.g., in the Export and Alias modals). This allows screen readers to correctly announce the purpose of the element.
* **Focus Management:** Modals (like "Change Alias" and "Export Chat") and dropdown menus are built to capture and manage focus. When menus are closed via the `clickOutside` directive, the DOM updates cleanly without leaving screen readers trapped in hidden elements.

### Keyboard Navigation
Full keyboard support is implemented to accommodate users who cannot use a mouse:
* Native `<button>` and `<input>` elements ensure automatic `Tab` indexing.
* Custom event listeners (`on:keydown`) are bound to critical inputs, allowing users to submit forms, send messages, or trigger actions natively using the `Enter` key without requiring a mouse click.

