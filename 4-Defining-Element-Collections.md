To define collections of elements, use the `elements` method instead of the `element` method:

```Ruby
  elements(:form_inputs) { browser.form(id: 'my_form').inputs }
```

This is accessed by:
```Ruby
$ form_inputs.class
# => InputCollection
```