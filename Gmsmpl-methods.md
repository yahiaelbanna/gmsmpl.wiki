We can Divide Gmsmpl methods into simple points:
 1. [Element](https://github.com/yahaielbnna/gmsmpl/wiki/Gmsmpl-methods#element)
 2. [Attributes](https://github.com/yahaielbnna/gmsmpl/wiki/Gmsmpl-methods#attributes)
 3. [Styling](https://github.com/yahaielbnna/gmsmpl/wiki/Gmsmpl-methods#styling)

let's discover each of them.

# Element

first, let's put Element methods in one place and then explain each of them.

1. element()
2. html(code)
3. text(text)
4. insert(elementTagName)
5. parent(order)
6. child(querySelector)
7. remove()
8. event(event, callBack)


***

### 1. element()
this returns your current element.

### 2. html(code)
It inserts the current element with the code that you type in the parameter.

> If you type it with pure Javascript it would be: `document.querySelector(querySelector).innerHTML=code`

### 3. text(text)
It inserts the current element with the text that you type in the parameter.

> If you type it with pure Javascript it would be: `document.querySelector(querySelector).innerText=text`

### 4. insert(elementTagName)
This function inserts into the element a new element that you are inter its tag name in the parameter.

> NOTE THAT: Gmsmpl will start work in the newly inserted element after this method runs.

> If you type it with pure Javascript it would be: 

```
var new_element = document.createElement(elementTagName);

document.querySelector(querySelector).appendChild(new_element);
```

### 5. parent(order)

this function returns the Gmsmpl to the element parent. if you didn't enter any order it will return you to the direct parent. But if you put an order it will return the parent that has the same order number from the element.

> NOTE THAT: the direct parent has order number = 1

> If you type it with pure Javascript it would be: `document.querySelector(querySelector).parentElement.parentElement...;`

### 6. child(querySelector)

this function returns the element selected child has the same query selector you entered in the parameter.

> If you type it with pure Javascript it would be: `document.querySelector(querySelector).querySelector(querySelector)`

### 7. remove()
this function removes the element from the page.

> If you type it with pure Javascript it would be: `document.querySelector(querySelector).remove()`

### 8. event(event, callBack)
This function sets an event listener to the element like [click, focus, input,...ETC].

You choose the event you want to add in the first parameter.

Then, you can start to call the function that will work when the event starts.

> If you type it with pure Javascript it would be:`document.querySelector(querySelector).addEventListener(event, function);`

### Example:

1. With Gmsmpl:

```
gm('body')
  .insert('div')
  .insert('button')
  .text('click me')
  .event('click', _ => {
    window.alert("it's works");
  })
  .parent(2) // will return to the body
  .insert('div')
  .html(`
                  <p>This text inserted from the script file</p>
                  <span>This element will be removed</span>
                `)
  .child('span')
  .remove();
           
```

The resulted HTML code:
```
<div>
     <button>click me</button>
</div>
<div>
      <p>This text inserted from the script file</p>                  
</div>
```

2. without Gmsmpl
```

let body = document.querySelector('body'),
  newDivElement_first = document.createElement('div'),
  newDivElement_secound = document.createElement('div'),
  newButtonElement = document.createElement('button');

body.appendChild(newDivElement_first);
newDivElement_first.appendChild(newButtonElement);
newButtonElement.innerText = 'click me';
newButtonElement.addEventListener('click', _ => {
  window.alert("it's work");
})
body.appendChild(newDivElement_secound);
newDivElement_secound.innerHTML = `<p>This text inserted from the script file</p>
                  <span>This element will be removed</span>`;
newDivElement_secound.querySelector('span').remove();


```

***

# Attributes

first, let's put Attribute methods in one place and then explain each of them.

1. addAttr(name,value)
2. getAttr(name)
3. removeAttr(name)
4. addClass(className)
5. removeClass(className)
6. toggleClass(className)
7. setId(ID)
8. removeId()


***

### 1. addAttr(name,value)

This function works to set an attribute to the element. 

> If you type it with pure Javascript it would be: `document.querySelector(querySelector).setAttribute(name,value)`

### 2. getAttr(name)

This function works to return the selected attribute's value. 

> If you type it with pure Javascript it would be: `document.querySelector(querySelector).getAttribute(name)`

### 3. removeAttr(name)

This function works to remove the selected attribute.

> If you type it with pure Javascript it would be: `document.querySelector(querySelector).removeAttribute(name)`

### 4. addClass(className)

This function works to set a class to the element.
className parameter could be:
1. String : will create one class you type.
2. Array  : will create all the classes in the array.

> If you type it with pure Javascript it would be: 
```
document.querySelector(querySelector).classList.add(className[1]);
document.querySelector(querySelector).classList.add(className[2]);
....

```

### 5. removeClass(className)
This function works to remove a class in the element.
ClassName parameter must be "String"

> If you type it with pure Javascript it would be: `document.querySelector(querySelector).classList.remove(className);`

### 6. toggleClass(className)
This function works to toggle a class in the element.
ClassName parameter must be "String"

> If you type it with pure Javascript it would be: `document.querySelector(querySelector).classList.toggle(className);`

### 7. setId(ID)
This function works to set the ID to the element.

### 6. removeId()
This function works to remove the ID of the element.


> If you type it with pure Javascript it would be: `document.querySelector(querySelector).classList.toggle(className);`


***

# Styling

1. getCssStyle
2. width
3. height
4. maxWidth
5. maxHeight
6. margin
7. padding
8. fontWeight
9. fontFamily
10. fontSize
11. bg / background
12. color
13. border
14. radius
15. TLradius
16. TRradius
17. BLradius
18. BRradius
19. shadow
20. position
21. top
22. bottom
23. left
24. right
25. transform
26. transition
27. z / zIndex
28. opacity
29. display
30. alignItems
31. justify / justifyContent
32. cursor
33. listStyle