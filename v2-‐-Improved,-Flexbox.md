
# HTML Section:

`        <div class="b-b wrapper-md" ng-show="!data.no_fields" aria-label="${Form}">`
          `<sp-cat-item item="::data.sc_cat_item"></sp-cat-item>`
          `<div ng-if="c.mandatory.length > 0" class="sc-cat-item-legend" ng-attr-role="{{c.isNative ? 'text' : undefined}}">`
            `<span class="fa fa-asterisk mandatory" title="${asterisk}" style="padding-right: .25rem">`
              `<span class="sr-only">${asterisk}</span>`
            `</span>`
            `<span>${Indicates required}</span>`
          `</div>`
          `<div class="custom-form-container">`
            `<form id="catalog-form">`
              `<div class="row">`
                `<sp-model form-model="::data.sc_cat_item" mandatory="c.mandatory"></sp-model>`
              `</div>`
            `</form>`
          `</div>`
        `</div>`


# CSS

`/* --- Custom form styling for justified right input boxes - Revised --- */`

`/* Target each form field container */`
`.custom-form-container .form-group {`
    `display: flex;`
    `flex-direction: row;`
    `align-items: baseline;`
    `justify-content: space-between; /* This is the key change */`
    `margin-bottom: 1rem;`
`}`

`/* Set a fixed width for the label to ensure all inputs align */`
`.custom-form-container .form-group .control-label {`
    `flex-basis: 200px; /* Adjust for your longest label */`
    `text-align: right;`
    `margin-right: 15px;`
    `padding-top: 5px;`
    `flex-shrink: 0; /* Prevents the label from shrinking */`
`}`

`/* Give the input box a fixed width and let it take its place */`
`.custom-form-container .form-group .form-control,`
`.custom-form-container .form-group .sn-select-basic {`
    `width: 100px; /* Set your desired input box width */`
    `flex-grow: 0; /* Prevents the input from growing */`
`}`


<img alt="image" src="https://github.com/user-attachments/assets/3fd6e717-3922-46ba-b95f-e0121d430358" />
