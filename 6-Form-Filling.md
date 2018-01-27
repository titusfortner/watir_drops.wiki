Watir Drops provides a convenience method `#fill_form` to automatically set the values of a form based on an object provided to the page's method. 

To use this feature, ensure that on any page that includes a form or elements that you want to interact with, you explicitly include the `FormHandling` module:
```Ruby
class LoginPage < WatirDrops::PageObject
  include WatirDrops::FormHandling
end
```

To fill a form, simply use the `#fill_form` method:
```Ruby
LoginPage.visit.fill_form {username: 'John', password: 'password'}
```
This method supports any object that can be converted to a Hash with `#to_h`, but it is recommended to use [`Watir Model`](http://github.com/titusfortner/watir_model).

The only requirement is that the name of the keys match the name of the elements:
```Ruby
class UserModel < WatirModel
  key(:username) { 'Fred Johnson' }
  key(:password) { 'Password123' }
  key(:submit) { true }
end
```
```Ruby
class LoginPage < WatirDrops::PageObject
  element(:username) { browser.text_field(label: 'Username')} 
  element(:password) { browser.text_field(label: 'Password')} 
  element(:submit) { browser.button(text: 'Login')} 

  page_url { "https://example.com/login" }
end
```

If the submit button element is named "submit," you can use `#submit_form` instead of `#fill_form`, which will click the element without needing to define it in the model.
```Ruby
class UserModel < WatirModel
  key(:username) { 'Fred Johnson' }
  key(:password) { 'Password123' }
end
```
```Ruby
class LoginPage < WatirDrops::PageObject
  include WatirDrops::FormHandling

  element(:username) { browser.text_field(label: 'Username')} 
  element(:password) { browser.text_field(label: 'Password')} 
  element(:submit) { browser.button(text: 'Login')} 

  page_url { "https://example.com/login" }
end
```
```Ruby
LoginPage.visit.submit_form UserModel.new 
```

Another option is to override the method to take specific actions before or after filling the form:
```Ruby
class LoginPage < WatirDrops::PageObject
  def fill_form(obj)
    obj.username.downcase!
    super(obj)
  end
end
```
