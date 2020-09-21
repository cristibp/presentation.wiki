# How it works?

Let's assume that we have a front-end application that keeps the translations in some JSON files:

***
JHipster using ReactJS use case:
> * Having a typescript file `register.tsx`

> * and a line of code with a reference to the translation key : 

> `minLength: { value: 5, errorMessage: translate('global.messages.validate.email.minlength') }`


> Then only one click on that line and then it shows all the occurrences of that key
> ![Example](https://media.giphy.com/media/h46oi3g6UW4kN4OKjb/source.gif)