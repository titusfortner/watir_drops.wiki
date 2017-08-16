Navigation is done with the `#visit` method.

The easiest means of navigation is to define a page_url in the Page Object with a basic string:
```Ruby
class LoginPage < WatirDrops::PageObject
  page_url { 'http://example.com/login' }
end
```
To navigate: `LoginPage.visit`
Just like with elements, we can pass in a parameter to navigate to a specific instance of a page object:
```Ruby
class UserPage < WatirDrops::PageObject
  page_url { |id| "http://example.com/user/#{id}" }
end
```
This allows you to access different elements by passing in parameters along with the name of the element. So `UserPage.visit(10)` is the same as `browser.goto("http://example.com/user/10)"`

If your page object is not merely on a static url page (like a single page app), you can navigate by defining `#goto` in the Page Object:
```Ruby
class AddressCreateModal < WatirDrops::PageObject
  def goto
    AddressPage.visit.add_address.click
  end  
end
```
This navigates to the AddressPage, then clicks a link in order to arrive at the AddressCreateModal: `AddressCreateModal.visit`
