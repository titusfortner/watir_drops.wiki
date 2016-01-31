Defined elements always evaluate to one of the Watir Element classes, which means all valid HTML tags are supported just as in Watir.
```Ruby
class Foo < WatirDrops::PageObject
  element(:foo) { browser.text_element(id: 'foo') }
end
```
```Ruby
$ Foo.new.foo.class
=> Watir::TextField
```
As a result, there are no default actions for any element defined in Watir Drops. You have to explicitly call `foo.text` or `foo.set 'bar'` if you want to use the element.

It also means that you can use any of the various ways that Watir allows you to locate methods without restriction.

Watir Drops requires you to write out the full definition of the element, this removes the need for a separate functionality for "sections." You can easily define them yourself and use them just like you could in Watir directly. Just replace browser with the name of the element you want to use as your parent element.
```Ruby
class Foo < WatirDrops::PageObject
  element(:section_one) { browser.div(id: 'section_one') }
  element(:foo) { section_one.text_element(id: 'foo') }
end
```

Watir Drops uses blocks to allow you to pass in information dynamically when desired.
```Ruby
class Foo < WatirDrops::PageObject
  element(:foo) { |index| browser.div(class: 'foo', index: index) }
end
```
This allows you to access different elements by passing in parameters along with the name of the element. So `Foo.new.foo(0)` will return the first div element that has a class 'foo', etc.

Another powerful feature is the ability to get a collection of elements by pluralizing the name of the element.
```Ruby
class Foo < WatirDrops::PageObject
  element(:address) { browser.div(id: 'address') }
end
```
```Ruby
$ Foo.new.addresses.class
=> Watir::DivCollection
```
