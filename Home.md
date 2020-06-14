# Welcome to the test-scores wiki!
This page will explain how the code works for this project.

## The HTML
**code:**
[`<meta charset="UTF-8">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/meta)
[`<meta name="viewport" content="width=device-width, initial-scale=1.0">`](https://www.w3schools.com/html/html_responsive.asp)
[`<title>Test Scores App</title>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/title)
[`<link rel="stylesheet" href="style.css">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/link)
[`<script></script>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script)
[`disabled`](https://www.w3schools.com/tags/att_input_disabled.asp)
***

 The Html document contains the HTML and Javascript code for the project. There is also a link to the css for the page. In the head section you will find the meta elements, title element, link element and finally the script element that allows the use of JavaScript.

 Following the head element is the body element which contains the contents of the page. Within the body element there is a main element and an h1 element.

 Lastly, there is a label and text field for the scores and a calculate button which are coded with <br> elements in-between to create line breaks. In these elements you will find that each element has an attribute or two with values. The most important one here is the disabled attribute on the results textarea box because it disables the text box so the user can't edit it. We are just using this to show where the results are going to show.

## The CSS
**code:**
[`*`](https://www.w3schools.com/cssref/sel_all.asp)
[`CSS Box Model`](https://www.w3schools.com/css/css_boxmodel.asp)
[`Attribute selector`](https://www.w3schools.com/css/css_attribute_selectors.asp)
***

The CSS begins with the `*` selector, I used this to set the padding and margin of all elements to 0 so I could have more control over the style and keep it consistent among browsers. I am not too worried about the CSS just because this project is more about JavaScript so styling will be kept to a minimum.

Following the `*` selector I applied styles to the body, main element, h1 element, label element and input elements. By looking at the CSS we can see that I changed fonts, colors, backgrounds, padding, alignments and width etc. One thing I would like to mention is the `Attribute Selectors` that was used to style the text input element and the button. Attribute selectors are another to style elements without using classes or IDs.


## The JavaScript
**code**:
[`use strict`](https://www.w3schools.com/js/js_strict.asp)
[`Function Expression`](https://developer.mozilla.org/en-US/docs/web/JavaScript/Reference/Operators/function)
[`toFixed()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/toFixed)
[`parseFloat()`](https://www.w3schools.com/jsref/jsref_parsefloat.asp#:~:text=The%20parseFloat()%20function%20parses,number%2C%20not%20as%20a%20string.)
[`conditional statements`](https://www.w3schools.com/js/js_loop_for.asp)
[`Js Best Practices`](https://www.w3schools.com/js/js_best_practices.asp)
[`JS Style guide`](https://www.w3schools.com/js/js_conventions.asp)
***

The JavaScript is embedded in the head section inside a script element. At first you will see the `use strict` directive which makes it easier to write secure JS code by throwing errors that otherwise wouldn't show. For example, with strict mode you cannot use variables that have not been declared. Following the strict directive are the global variables that the functions will use. These are global because we need to keep track of the values and multiple functions use some of the variables. If the variables were local scoped they would not work properly. Moving on, there is a function expression that returns an element with the specified id. I used this because it is easier to type $ instead of document.getElementById() each time I wanted to get an element by their id.

Next, we have the function expression that calculates the MPG. This function takes two arguments one for miles and one for gallons. Then to get the mpg we have to divide the miles by the gallons used and store the result in a variable. Next, we need to account for decimal places so we need to round the result to one decimal place. To do that, we needed to apply the `tofixed()` method of the number object to the mpg variable and store that result in another variable. Lastly, we need to return the mpg value otherwise the function expression will not return a value and the result will be undefined.

The following function expression will display the results from the calculation and put them in the textarea.

The following functions calculate the average score, highest score, and lowest score. Each function only does one thing so they are easier to maintain and debug. The code if pretty straight forward, as you can see the calcAvg function divides the total of the values by the number of values then it is parsed so we convert the string into a number then it is stored in a variable. The function that calculates the highest number was done with a for loop that compares the current high score with the values entered to make sure that it is indeed the highest score. If it is not the highest then the score that is will replace the current high score. Similarly, the lowest score function does the same thing with the addition of a conditional statement that assigns the first entry as the lowest score so that there is not an empty value. Then it proceeds to check through the entries to make sure the lowest score is the lowest otherwise it will be replaced by the lowest score. This was mainly done so I could work with loops and arrays. I could have also just compared the lowest/highest score with the entry and assigned it as necessary.

Next, the processEntries function processes the entries, sets the total, and pushes the entry into the array so we can keep track of all the entries and put the focus back on the text box. This function will call the functions above it if the entry is a number otherwise the error message displays on the screen and the isValid flag is set to false. 

Finally, we have our onload event handler which attaches the processEntries function to the submit button in the html and we also add focus to the miles textbox when the page is loaded.