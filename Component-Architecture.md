The Aura version of this repository combined both the component primitives and building blocks into large and inflexible parts. The LWC components take a different tact and follow the separation of concerns to split the primitives from the building blocks. Components meant for low-code usage are suffixed with "Builder".

## 1. Primitive Components: The "Raw" Building Blocks

`force-app`

These components are the pure, direct port of the USWDS component. They are un-opinionated about their content and focus on encapsulating the USWDS markup, styling, and JavaScript logic. They are not intended to be directly exposed to the builder.

**Key Characteristics of Primitives:**

* Lean and Focused: Each component has a single responsibility (e.g., an accordion section, an accordion container).
* Developer-Centric API: They expose their state and behavior through JavaScript properties (@api) and custom events.
* Content Agnostic (Uses Default Slots): They use a default, unnamed <slot> to accept any content a developer wants to place inside.
* Not Exposed in Builder: Their .js-meta.xml file has isExposed set to false.

### Example: Primitive Accordion Components

You would create two primitives for the accordion:

#### A) `uswdsAccordionSection` (A single expandable section)

This component represents one "drawer" of the accordion.

`uswdsAccordionSection.html`

```html
<template>
    <h2 class="usa-accordion__heading">
        <button class="usa-accordion__button"
                aria-expanded={isExpanded}
                aria-controls={sectionId}
                onclick={handleHeaderClick}>
            {header}
        </button>
    </h2>
    <div id={sectionId} class="usa-accordion__content usa-prose" hidden={isContentHidden}>
        <!-- This default slot is a placeholder for this section's content -->
        <slot></slot>
    </div>
</template>
```

`uswdsAccordionSection.js`

```js
import { LightningElement, api } from 'lwc';

export default class UswdsAccordionSection extends LightningElement {
    @api header;
    @api sectionId;

    // Internal state management
    isExpanded = false;

    get isContentHidden() {
        return !this.isExpanded;
    }

    // Public method that can be called by a parent container
    @api
    toggle(expand) {
        this.isExpanded = typeof expand === 'boolean' ? expand : !this.isExpanded;
    }

    // Notifies a parent container that this section's header was clicked
    handleHeaderClick() {
        const customEvent = new CustomEvent('sectiontoggle', {
            bubbles: true,
            composed: true,
            detail: {
                id: this.sectionId,
                isExpanded: this.isExpanded
            }
        });
        this.dispatchEvent(customEvent);
    }
}
```

#### B) `uswdsAccordionContainer` (The accordion wrapper)

This component manages the overall accordion behavior, like allowing only one section to be open at a time.

`uswdsAccordionContainer.html`

```html
<template>
    <!-- The 'onsectiontoggle' listens for the event from the child sections -->
    <div class="usa-accordion" onsectiontoggle={handleSectionToggle}>
        <!-- This default slot is where a developer would place multiple <c-uswds-accordion-section> components -->
        <slot></slot>
    </div>
</template>
```

`uswdsAccordionContainer.js`

```js
import { LightningElement, api } from 'lwc';

export default class UswdsAccordionContainer extends LightningElement {
    @api allowMultipleOpen = false;

    handleSectionToggle(event) {
        const toggledSectionId = event.detail.id;

        // Find all accordion sections passed into the slot
        const sections = this.querySelectorAll('c-uswds-accordion-section');

        sections.forEach(section => {
            if (section.sectionId === toggledSectionId) {
                // Toggle the one that was clicked
                section.toggle();
            } else if (!this.allowMultipleOpen) {
                // If only one can be open, close all others
                section.toggle(false);
            }
        });
    }
}
```
Note: These primitives are now powerful, reusable building blocks for developers.

## 2. Composite Components: The "Builder-Ready" Experience

`builder-app`

This is the component you will expose to the LWR builder. It uses your primitive components internally and provides a friendly, low-code interface for site builders using @api properties for simple configuration and named slots for complex content.

**Key Characteristics of Composites:**
* Builder-Friendly: Designed to be intuitive for admins in Experience Builder.
* Uses Primitives: Composes its structure from one or more primitive components.
* Exposed in Builder: Its .js-meta.xml has isExposed set to true and targets lightningCommunity__Default.
* Configurable Content (Uses Named Slots): It defines named <slot>s that appear as drag-and-drop regions in the builder.

**Example:** accordionBuilder (The component for the LWR palette)

This component will provide a pre-set number of accordion sections and expose their content areas as named slots.

`accordionBuilder.html`

```html
<template>
    <!-- We use our primitive container -->
    <c-uswds-accordion-container allow-multiple-open={allowMultipleOpen}>

        <!-- Section 1: We use our primitive section -->
        <c-uswds-accordion-section header={section1Title} section-id="builder-section-1">
            <!--
                The content for the NAMED slot "section1Content" from the parent (the builder page)
                gets passed into the DEFAULT slot of the child (c-uswds-accordion-section).
            -->
            <slot name="section1Content"></slot>
        </c-uswds-accordion-section>

        <!-- Section 2: We use our primitive section -->
        <c-uswds-accordion-section header={section2Title} section-id="builder-section-2">
            <slot name="section2Content"></slot>
        </c-uswds-accordion-section>

        <!-- Section 3: We use our primitive section -->
        <c-uswds-accordion-section header={section3Title} section-id="builder-section-3">
            <slot name="section3Content"></slot>
        </c-uswds-accordion-section>

    </c-uswds-accordion-container>
</template>
```

`accordionBuilder.js`

```js
import { LightningElement, api } from 'lwc';

// This JS file can be very simple, as most logic is in the primitives.
// It just needs to declare the @api properties for the builder.
export default class AccordionBuilder extends LightningElement {
    @api section1Title = 'Section 1';
    @api section2Title = 'Section 2';
    @api section3Title = 'Section 3';
    @api allowMultipleOpen = false;
}
accordionBuilder.js-meta.xml (The key to the builder experience)<?xml version="1.0" encoding="UTF-8"?>
<LightningComponentBundle xmlns="http://soap.sforce.com/2006/04/metadata">
    <apiVersion>59.0</apiVersion>
    <isExposed>true</isExposed>
    <masterLabel>USWDS Accordion</masterLabel>
    <description>A configurable accordion component for builder pages.</description>
    <targets>
        <target>lightningCommunity__Default</target>
    </targets>

    <targetConfigs>
        <targetConfig targets="lightningCommunity__Default">
            <!-- These properties appear in the builder's property panel -->
            <property name="section1Title" type="String" label="Section 1 Title" default="Section 1"/>
            <property name="section2Title" type="String" label="Section 2 Title" default="Section 2"/>
            <property name="section3Title" type="String" label="Section 3 Title" default="Section 3"/>
            <property name="allowMultipleOpen" type="Boolean" label="Allow Multiple Sections Open" default="false"/>

            <!-- These slots appear as drag-and-drop regions in the builder -->
            <slot name="section1Content" label="Section 1 Content Area"></slot>
            <slot name="section2Content" label="Section 2 Content Area"></slot>
            <slot name="section3Content" label="Section 3 Content Area"></slot>
        </targetConfig>
    </targetConfigs>
</LightningComponentBundle>
```
