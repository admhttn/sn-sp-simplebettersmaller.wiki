### Customizing Service Portal Catalog Forms: Side-by-Side Labels and Reduced Input Width

This guide will show you how to modify a **ServiceNow Service Portal** widget to reduce the width of form fields and position their labels to the left instead of above. We'll use **AngularJS** and **Flexbox CSS** to create a cleaner, more compact form design.

The standard ServiceNow Service Catalog widget uses a default Bootstrap layout that stacks labels and input fields vertically. By applying custom CSS, we can change this to a horizontal layout, which is useful for forms with many fields or for optimizing screen space.

---

### Step 1: Modify the Body HTML Template

First, we need to wrap the form fields in a new container `div`. This container will be the target for our custom CSS. The widget uses an `<sp-model>` directive to render the form fields. It's important to leave this directive's structure intact so the form functions correctly. We'll simply add a new `div` around the `<form>` element.

Replace the existing `<div>` that contains your form (the `b-b wrapper-md` block) with the following code. This introduces a new `div` with the class **`custom-form-container`**.

#### Body HTML Template (Modified Snippet)
```html
<div class="b-b wrapper-md" ng-show="!data.no_fields" aria-label="${Form}">
  <sp-cat-item item="::data.sc_cat_item"></sp-cat-item>
  <div ng-if="c.mandatory.length > 0" class="sc-cat-item-legend" ng-attr-role="{{c.isNative ? 'text' : undefined}}">
    <span class="fa fa-asterisk mandatory" title="${asterisk}" style="padding-right: .25rem">
      <span class="sr-only">${asterisk}</span>
    </span>
    <span>${Indicates required}</span>
  </div>
  <div class="custom-form-container">
    <form id="catalog-form">
      <sp-model form-model="::data.sc_cat_item" mandatory="c.mandatory"></sp-model>
    </form>
  </div>
</div>
```


### Step 2: Add Custom CSS

Add the following CSS rules to your widget's CSS editor. This code uses **Flexbox** to control the layout and styling of the form elements.

#### CSS (New additions)
```css
/* --- Custom form styling to place labels on the left --- */

/* Target the container and apply Flexbox to each form-group */
.custom-form-container .form-group {
    display: flex;
    flex-direction: row;
    align-items: baseline; /* Aligns the label text with the input field */
}

/* Set a fixed width for the label */
.custom-form-container .form-group .control-label {
    flex-basis: 150px; /* Adjust this value to change the label's width */
    text-align: right; /* Aligns the label text to the right */
    margin-right: 15px; /* Adds space between the label and the input */
    padding-top: 5px; /* Adjusts vertical alignment */
}

/* Reduce the width of the input boxes */
.custom-form-container .form-group .form-control {
    width: 300px; /* Adjust this value to change the input box width */
}

/* Apply the same width to select boxes for consistency */
.custom-form-container .form-group .sn-select-basic {
    width: 300px;
}
```


### How It Works

* **`display: flex`**: This is the core of the solution. By applying Flexbox to the **`.form-group`** container, we enable powerful layout capabilities. The `form-group` is the standard Bootstrap class that wraps each field (label and input) on the page.
* **`flex-direction: row`**: This tells Flexbox to arrange the child items—in this case, the label and the input field—horizontally, side-by-side.
* **`align-items: baseline`**: This property ensures that the text of the label aligns perfectly with the text of the input field, creating a clean, professional look.
* **`flex-basis: 150px`**: This CSS property sets the initial size of the label. The `150px` value gives a fixed width to the label, preventing it from growing or shrinking. You can easily change this value to make your labels wider or narrower.
* **`width: 300px`**: This rule directly targets the input fields (**`.form-control`** and **`.sn-select-basic`**) and sets a new, reduced width. This is what makes your input boxes smaller.



<img width="2226" height="1740" alt="image" src="https://github.com/user-attachments/assets/c0431ddd-ea6f-4e06-8bca-962aeaf77132" />

<img width="2180" height="1194" alt="image" src="https://github.com/user-attachments/assets/89b180ef-0209-4acd-9dbb-19280a9d9d37" />


<img width="2150" height="1140" alt="image" src="https://github.com/user-attachments/assets/03277122-3df8-48ba-8150-f6e22452dd87" />
