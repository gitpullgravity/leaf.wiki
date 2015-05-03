Elements in leaf aspire to be a lot like html elements, and borrow a lot of the same goals of web components.

However, elements in leaf have some responsibilities to uphold: 

- If they intend to communicate with each other, they must use the [Communications](https://github.com/gitpullgravity/leaf/wiki/Communications) interface.

- If they wish to allow other elements to be nested within themselves, they must use the [Nesting](https://github.com/gitpullgravity/leaf/wiki/Nesting) interface

- Elements must be fully packaged with the [leaf SDK](https://github.com/gitpullgravity/leaf-sdk)

- If the elements are to be modified in anyway, it should do so via the [Decorator ???](https://github.com/gitpullgravity/leaf/wiki/Decorators)

- Elements will also have access to a shared User model and may only manipulate that via a set of registered actions (see [here](https://github.com/gitpullgravity/leaf/wiki/)). 

