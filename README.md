# Event Driven Programming

Event delegation is a design pattern in JavaScript that helps manage events on multiple elements efficiently. It works by putting a single event listener on a parent element instead of on each individual child. This technique is especially useful for elements that are added to the page dynamically.

What Is It? 🤔
Imagine you're managing a pizza restaurant. Instead of assigning a waiter to each customer, you have just one waiter for the whole dining room. When a customer at any table needs something, that waiter sees it and goes to serve them. Event delegation is just like this: you put one event listener on a parent element (the "dining room") to handle all the events on its children (the "customers").

This works because of event bubbling. When you click on a child element, the click event "bubbles up" to all of its parent elements. The single listener on the parent element "catches" this bubbling event. You can then use event.target to figure out which specific child was clicked and perform an action on it. This method is more efficient because it uses less memory and automatically works for new elements that you add to the page later.
