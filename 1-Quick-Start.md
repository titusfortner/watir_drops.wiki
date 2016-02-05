Watir Drops has 3 basic components
 1. Element definitions --> These evaluate to instances of Watir::Element classes
 2. Page location definition
 3. Action methods for the page

```Ruby
class LoginPage < WatirDrops::PageObject
  element(:username) { browser.text_field(label: 'Username')} 
  element(:password) { browser.text_field(label: 'Password')} 
  element(:submit_login) { browser.button(text: 'Login')} 

  page_url { "https://example.com/login" }

  def login(user_model)
    self.username = user_model.username
    self.password = user_model.password
    submit_login.click
  end
end
```
Create the WatirModel that will store the data you need:
```Ruby
class UserModel < WatirModel
  key(:username) { 'Fred Johnson' }
  key(:password) { 'Password123' }
end
```
Access them in your code like this (RSpec example):
```Ruby
require 'watir_session'
WatirSession.start
describe "Login Page" do
  before(:each) { WatirSession.before_each }
  after(:each) { WatirSession.after_each }

  it 'can log in' do
    user = UserModel.new
    LoginPage.visit.login(user)
    expect(LoginPage.use.submit_login).to not be_present
  end
end
```