If we add a symbol `required:true` into `page_url` or element definition,  or if we use the method _page_title_ like the following:

    ```Ruby
    class PageRequired < WatirDrops::PageObject
      page_url (required: true) { 'https://www.google.ca/?gws_rd=ssl' }
      page_title { 'Google' }
      element(:search, required : true) { browser.text_field(id: 'lst-ib') }
    end
```

_PageRequired.visit_ will automatically verify the correctness of url, title and  presents of required elements for the current page. If verification fails, an exception: _Selenium::WebDriver::Error::WebDriverError_ will be raised. 

This happens since visit automatically calls an instance method _on_page?_ to verify the correctness of page if any component is ‘required’ to be verified.

We can also call _PageRequired.new.on_page?_ directly, which will simply return the verification result _true_ or _false_. 

However,  if a page is defined, but nothing is required to be verified like following: 

    class NoneRequired < WatirDrops::PageObject
      page_url { 'http://bit.ly/watir-webdriver-demo' }
      element(:search) { browser.text_field(id: 'lst-ib') }
    end


_NoneRequired.visit_ will not verify anything and _NoneRequired.new.on_page?_ will throw an exception since you are asking verification but nothing is verifiable!
