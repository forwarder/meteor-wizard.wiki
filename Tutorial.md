Welcome to the meteor-wizard wiki!

Below is a quick run through to understand this package a little better and how to use it.

First we look at the `{{> wizard }} template`

```
<template name="basicWizard">
  {{> wizard id="basic-wizard" steps=steps}}
</template>

``` 
This template takes your `steps` and turn them into step based forms. 
```
Schema = {};
Schema.information = new SimpleSchema(...);
Schema.confirm = new SimpleSchema(...);

Template.basicWizard.helpers({
  steps: function() {
    return [{
      id: 'information',
      title: 'Information',
      schema: Schema.information
    },{
      id: 'confirm',
      title: 'Confirm',
      schema: Schema.confirm,
      onSubmit: function(data, wizard) {
        // submit logic
      }
    }]
  }
});
```

Now we look at custom templates using `{{#autoForm}} or {{>quickForm}}`

Before we go ahead and start creating our forms, we have to first understand how `{{> wizard }}` behaves. If you have already created a bunch of step forms e.g. `{{> stepOneForm }}`, `{{> stepTwoForm}}` and `{{> stepThreeForm}}`, `{{> wizard }}` takes all the the 3 forms and display them consecutively based on the sequence in `steps` variable. 

Example: 

```
<template name="stepOneForm">
    {{> quickForm ... }} 
</template>

<template name="stepTwoForm">
 {{#autoForm }}
   {{> afQuickField name="foo" }}
   {{> wizardButtons }}
 {{/autoForm }}

<template name="stepThreeForm"}}
</template>
``` 

