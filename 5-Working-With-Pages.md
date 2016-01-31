There are 3 basic ways to access a Watir Drops Page Object.

 1. `LoginPage.new`
 2. `LoginPage.visit`
 3. `LoginPage.use`

You can use any of these methods procedurally or the last two functionally.

Procedurally:
```Ruby
landing_page = LandingPage.visit
landing_page.log_in.click

login_page = LoginPage.use
login_page.fill_form(user)
```
Procedurally, `LoginPage.new` and `LoginPage.use` behave the same way

Functionally:
```Ruby
LandingPage.visit do |landing_page|
  landing_page.log_in.click
end

LoginPage.use do |login_page|
  login_page.fill_form(user
end
```