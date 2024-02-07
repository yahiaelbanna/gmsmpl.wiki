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