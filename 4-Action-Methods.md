Watir Drops provides a few convenience features.

With Watir, there are different methods for each element to populate form data.
In addition to being able to pass in `#set` to a Radio element, `#select` to a Select element, and `#click` to a CheckBox element, etc, you can populate data with an equals sign.
```Ruby
class Foo < WatirDrops::PageObject
  element(:foo) { browser.check_box(id: 'foo') }
  element(:bar) { browser.text_field(id: 'bar') }
  element(:foobar) { browser.select_list(id: 'foobar') }

  def do_things
    self.foo = true
    self.bar = 'Text Details'
    self.foobar = 'Select Option'
  end
end
```
This can be leveraged to accomplish some automatic form filling. This currently works with multiple data objects, but WatirModel is preferred.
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
When the names of the elements in the PageObject and the names of the keys in the Model, the forms can be filled out automatically with the `#fill_form` method:
```Ruby
LoginPage.visit.fill_form(UserModel.new)
```
This feature can be used with great flexibility merely by changing the names of keys and elements. For example, removing the :submit key from the Model:
```Ruby
class UserModel < WatirModel
  key(:username) { 'Fred Johnson' }
  key(:password) { 'Password123' }
end
```
```Ruby
class LoginPage < WatirDrops::PageObject
  element(:username) { browser.text_field(label: 'Username')} 
  element(:password) { browser.text_field(label: 'Password')} 
  element(:submit) { browser.button(text: 'Login')} 

  page_url { "https://example.com/login" }

  def fill_form(user)
    super
    submit.click
  end
end
```

