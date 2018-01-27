1. Inherit from PageObject
```Ruby
class LoginPage < WatirDrops::PageObject

end
```

2. Define the Page URL (optional but encouraged)
```Ruby
  page_url { "https://example.com/login" }
```

3. Define Elements:
```Ruby
  element(:username) { browser.text_field(label: 'Username')} 
  element(:password) { browser.text_field(label: 'Password')} 
  element(:submit_login) { browser.button(text: 'Login')} 
```

4. Create Action Methods:
```Ruby
  def login(user_model)
    self.username = user_model.username
    self.password = user_model.password
    submit_login.click
  end
```

Access them in your code like this (RSpec example):
```Ruby
describe "Login Page" do
  it 'can log in' do
    WatirDrops::PageObject.browser = Watir::Browser.new
    login_page = LoginPage.visit
    login_page.login(username: 'Jonny',
                     password: 'Appleseed')
    expect(login_page.submit_login).to_not be_present
  end
end
```