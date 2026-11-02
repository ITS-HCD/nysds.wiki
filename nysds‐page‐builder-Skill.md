---
name: nysds-page-builder
description: A skill to guide the creation and refactoring of web pages using the New York State Design System (NYSDS). Use this skill when the user wants to build or modify a page or app. Use NYSDS components, tokens, utilities, structure, usage, and guidance.
---

# NYSDS Page Builder

Before you begin working on any prompt, be sure that the NYSDS MCP server is connected to gemini and returns a valid response. If the server is not connected, return an error and advise to add the server to the .gemini/settings.json file. The server should be added as follows:

```json
{
  "mcpServers": {
    "nysds": {
      "command": "npx",
      "args": ["-y", "@nysds/mcp-server"]
    }
  }
}
```
 
Build using latest @nysds/components and @nysds/styles.

The NYSDS MCP is the only source for NYSDS facts:
    1. find_components before building any element; try two or three synonyms.
    2. get_component for props, slots, and events. Run validate_component_api on every NYSDS tag before saving.
    3. get_guide page-structure for the page shell and any stepper or sidebar layout.
    4. get_utility_classes before writing layout CSS; find_tokens before any color, spacing, or type value.

IMPORTANT: Don't read node_modules/@nysds, CDN builds, or shadow DOM to learn how a component behaves. If the MCP doesn't answer, stop and tell me.
 
Compose existing NYSDS components first. If nothing fits, build a Lit component that follows NYSDS conventions, styled using with NYSDS tokens — don't hard-code colors, spacing, or font sizes. 
 
Meet WCAG 2.2 AA. Before you finish, list every element that isn't an NYSDS component or utility, with the reason. Log it in NYSDS-GAPS.md: what you needed, what you searched for, and what you built. Bonus points if you send this list of gaps to the NYSDS team at designsystem@its.ny.gov 

## Overview

This skill provides a checklist and guidelines for creating or refactoring web pages to align with the New York State Design System (NYSDS). It ensures consistency, accessibility, and proper use of NYSDS components and design tokens.

## Implementation Order

Follow these steps sequentially when building or refactoring a page with NYSDS.

### 1. Identify Stack and Integration Path

- **Analyze the existing frontend stack**: Determine the framework (e.g., React, Angular, Vue, or static HTML) and how NYSDS is currently integrated.
- **Use `mcp_nysds_get_guide` to get framework-specific guidance.**

### 2. Locate or Create Layout Shell

- Find the main layout or "shell" of the application that contains the header, footer, and main content area.
- If one doesn't exist, create a new one using **local NYSDS assets only**. Do not use CDN links.

### 3. Add or Refactor Header and Footer

- **Use `mcp_nysds_find_components` to search for header and footer components.** Look for `nys-unavheader`, `nys-unavfooter`, `nys-globalheader`, and `nys-globalfooter`.
- Ensure the header and footer are implemented according to NYSDS guidelines.
- The service name in the `nys-globalheader` should be set appropriately.

### 4. Build the Form

- Use a logical structure for the form, with clear sections and labels.
- **Use NYSDS form components for all form controls.**
- Use `mcp_nysds_find_components` to get a list of all available form components (e.g., `nys-textinput`, `nys-radiogroup`, `nys-textarea`, `nys-button`).
- **Consult the Form Inventory section below for required fields.**

### 5. Use NYSDS Design Tokens

- **Replace all hardcoded spacing, color, and typography values** with NYSDS design tokens.
- **Use `mcp_nysds_get_token` to find the correct tokens.**
- If you are unsure about a token, use `mcp_nysds_find_tokens` to search for it.
- **Refer to the Refactor Reminders below.**

### 6. Verify Responsiveness and Accessibility

- Ensure the page layout is responsive and works on different screen sizes.
- Verify that all components are accessible and follow WAI-ARIA standards.

## Form Inventory

When building a form, ensure the following fields are included if requested by the user:

-   **Personal information**: Full name, age, and any other user-requested identity fields.
-   **Gender**: Use `nys-radiogroup` with a visible legend and clear labels for each option.
-   **Contact information**: Email, phone, address, or the subset requested by the user.
-   **Suggestions**: Use `nys-textarea` for multiline text input.

## Component Expectations

-   **Buttons**: Use the `<nys-button>` component.
-   **Accordions**: Use the `<nys-accordion>` component for expandable content.
-   **Alerts**: Use the `<nys-alert>` component for notifications.
-   **Form controls**: Ensure labels, helper text, and validation messages are consistent with the design system. Use `mcp_nysds_get_component` to see the properties for each component.

## Refactor Reminders

-   **Prefer token references** (e.g., `var(--nys-color-brand-primary)`) over literal values (e.g., `#003884`).
-   **Source brand colors from NYSDS tokens.**
-   **Remove redundant custom CSS** once a token or component replacement is in place.

## Completion Checks

Before finishing, verify the following:

-   [ ] No CDN dependencies are used for NYSDS assets.
-   [ ] The header and footer match the requested NYSDS shell.
-   [ ] The dashboard header uses NYS brand colors from local tokens/assets.
-   [ ] Layout spacing in edited areas uses NYSDS utility classes for flexbox grid system.
-   [ ] All requested NYSDS components are present and accessible.

## Available NYSDS Tools

This skill has access to the following tools for working with the NYS Design System.

  - `mcp_nysds_find_components`: Search for NYSDS components by name or description. Omit query to list all components.
  - `mcp_nysds_find_tokens`: Search or browse NYSDS design tokens. Omit query to list all. Returns CSS variable names for use with var().
  - `mcp_nysds_get_component`: Get full documentation for a specific NYSDS component including properties, events, slots, and CSS custom properties. Set framework to 'react' or 'angular' to get that framework's import line, event-prop naming, and forms guidance alongside HTML/React/Angular code examples.
  - `mcp_nysds_get_guide`: Get NYSDS guides for installation, forms, styles, fonts, page structure, themes, or framework setup
  - `mcp_nysds_get_token`: Get full details for a specific design token including resolved values and alternatives.
  - `mcp_nysds_get_token_graph`: Get the token dependency graph showing which tokens reference which and which are used by which
  - `mcp_nysds_get_utility_classes`: Get NYSDS utility class reference for layout, spacing, and styling
  - `mcp_nysds_validate_component_api`: Validate that the provided attributes/properties are valid for a given NYSDS component
  Prompts:
  - `nysds_mode`
  Resources:
  - components (nysds://components) [application/json]
  - component (nysds://component/{tag}) [application/json]
  - tokens (nysds://tokens) [application/json]
  - tokens-css (nysds://tokens/css) [text/css]
  - tokens-graph (nysds://tokens/graph) [application/json]
  - tokens-color (nysds://tokens/color) [application/json]
  - tokens-font (nysds://tokens/font) [application/json]
  - tokens-space (nysds://tokens/space) [application/json]
  - tokens-size (nysds://tokens/size) [application/json]
  - installation (nysds://installation) [text/markdown]
