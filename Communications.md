Elements can communicate with each other via an agreed upon interface. 

`publish`: a means to **actively** inform others of an event.

`subscribe`: a means to bind to the **active** `publish`ed events of other elements.

`expose`: a means to **passively** inform others of properties.

`observe`: a means to bind to the **passive** `expose`d properties of other elements.

In `publish`+`subscribe` actions are invoked by the publisher without the subscriber requiring any previous knowledge of the existence of the publisher. For instance, if the event were simply "bounce", any element might subscribe and any other element might publish the event. Obviously, this solution is not infinitely scalable, as elements created by two different developers might step on each other's events. However, it's important to allow a global scope to identify the most common and basic events, leaving the event scoping problem for a future date.

In `expose`+`observe`, on the other hand, the observer must know about the exposer in order to bind to it. Each observable entity can choose to dumbly expose what it knows about itself and let other elements make decision (or not) with the exposed information. These will likely be authored event bindings, such as enacting a page transition when all elements on the page expose the finished property.
