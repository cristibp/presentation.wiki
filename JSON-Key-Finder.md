JSON Key Finder plugin was initially developed starting from a basic need.
<br/>
Let's assume that we have a front-end application that keeps the translations in some JSON files:
<br/>
Having a typescript file `register.tsx` 
<br/>
and a line of code with a reference to the translation key `minLength: { value: 5, errorMessage: translate('global.messages.validate.email.minlength') }`
<br/>
-> only one click on that line and then it shows you all the occurrences of that key
![Example](https://media.giphy.com/media/h46oi3g6UW4kN4OKjb/source.gif)