The easiest way to define an url is with a basic string:
```Ruby
class LoginPage < WatirDrops::PageObject
  page_url { 'http://example.com/login' }
end
```

Just like with elements, we can pass in a parameter for a specific instance of a page:
```Ruby
class UserPage < WatirDrops::PageObject
  page_url { "http://example.com/user/#{id}" }
end
```
This allows you to access different elements by passing in parameters along with the name of the element. So `UserPage.visit(10)` is the same as `browser.goto("http://example.com/user/10)"`

If your page object is not merely on a static url page (like a single page app), you can overwrite the #goto method:
```Ruby
class AddressCreateModal < WatirDrops::PageObject
  def goto
    AddressPage.visit.add_address.click
  end  
end
```
This navigates to the AddressPage, then clicks a link in order to arrive at the AddressCreateModal: `AddressCreateModal.visit`
