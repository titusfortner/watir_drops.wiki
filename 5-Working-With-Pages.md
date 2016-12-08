There are 3 basic ways to access a Watir Drops Page Object.

 1. `LoginPage.new`
 2. `LoginPage.visit`
 3. `LoginPage.use`

Procedurally (`visit` or `new`):
```Ruby
landing_page = LandingPage.visit
landing_page.log_in.click

login_page = LoginPage.new
login_page.fill_form(user)
```

Functionally (`visit` or `use`):
```Ruby
LandingPage.visit do |landing_page|
  landing_page.log_in.click
end

LoginPage.use do |login_page|
  login_page.fill_form(user)
end
```