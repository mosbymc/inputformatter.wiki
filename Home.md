# **formatter.js**


The formatter currently works on the keypress event to format input by the user in a web for text input. To use the formatter, either the input itself, or a parent container (preferably the form) needs to have the class "formatInput".

    <form id="fieldValidate1" class="formatInput">

In addition, each input that you want to be formatted need an attribute called "data-inputformat", the value of which should be set to the format you would like to have. 

    <input type="text" id="fv1homephone" data-inputformat="({{###}}) {{###}}-{{####}}"/>

In the future, I plan on the formatter support regex as well as a simplified pattern scheme, but for the time being, it only supports the simply pattern scheme.

**Pattern Scheme**

'{{' and '}}' - used to delimit areas of user input. Anything inside the double brackets will be treated as a value that the user can enter into the text input. Anything not inside the double brackets will be treated a a literal value and added to the user input as the user types.

'#' - any single digit

'0' - zero or one digit

'Z' - any single upper or lower case character

'a' - zero or one upper or lower case character

'*' - wildcard; any character