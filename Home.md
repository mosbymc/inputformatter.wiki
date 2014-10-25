# **formatter.js**


The formatter currently works on the keypress and paste events to format input by the user in a text input. To use the formatter, first it must be initialized. To do so, call the init function on the formatter.

    formatter().init();

In the view, either the input itself, or a parent container (preferably the form) needs to have the class "formatInput". This tells the formatter that the inputs should be formatted and allows for dynamically turning off formatting by removing the class.

    <form id="fieldValidate1" class="formatInput">
or

    <input type='text' id='fv1fName' class="formatInput" data-inputformat="{{ZZZ}}- -{{ZZZZZZ}}"/>

In addition, each input that you want to be formatted need an attribute called "data-inputformat", the value of which should be set to the format you would like to have. 

    <input type="text" id="fv1homephone" data-inputformat="({{###}}) {{###}}-{{####}}"/>

If the formatInput class is put on the parent DOM element, then any child of that element that has a data-inputformat attribute will have the formatter run against it.

In the future, I plan on the formatter supporting regex as well as a simplified pattern scheme, but for the time being, it only supports the simply pattern scheme.

**Pattern Scheme**

'{{' and '}}' - used to delimit areas of user input. Anything inside the double brackets will be treated as a value that the user can enter into the text input. Anything not inside the double brackets will be treated a a literal value and added to the user input as the user types.

'#' - any single digit

'a' - any word character (alphanumeric)

'Z' - any single upper or lower case character

'@' - any non-word character (non-alphanumeric)

'd' - and non-digit character

's' - any non-whitespace character

'*' - wildcard; any character