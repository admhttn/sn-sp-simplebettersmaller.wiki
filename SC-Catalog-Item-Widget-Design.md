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