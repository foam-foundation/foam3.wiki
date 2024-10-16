Question: How do you specify and enforce invariants in your models?

Answer:

We use reactive programming to maintain some invariants: https://www.youtube.com/watch?v=-fbq-_H6Lf4

We have a nice way of modeling the State Pattern so that certain methods of an object can be state dependent.

Properties can have code run pre/post the setter and also validation code called on the setter. We don't try to abstract away the underlying language(s) for this. Ex.:

    properties: [
      {
        class: 'Int',
        name: 'age',
        help: '...',
        preSet: function(oldValue, newValue) {...},
        postSet: function(oldValue, newValue) { ... },
        validate: function(age) {
          assert(age >= 0 && age < MAX_AGE, '...');      
       }
    }

But if this app also needs to run in Java, then we add:
   javaValidate: `if ( age <0 || age > MAX_AGE ) throw(...);`

We could also have Java or Swift versions of preSet, postSet and other Property properties as well.

When we see a particular pattern be used enough times, then we'll just introduce a new Property property for it, like for the above, we would just use:

      minValue: 0,
      maxValue: MAX_AGE

Similarly, we have properties for maxLength, pattern, etc.

This is the general pattern for FOAM: leave the developer to write small bits of code in each target language, unless/until higher-level patterns emerge, then model those as well.
 
We also have model-level validations for things which don't involve a single property, like that the end date is after the start date.

We're not trying to abstract away the underlying target languages, unless it is easy to do so. We're not trying to be a 100% solution. We don't mind if you have to write 2% of the code, or even if you have to write 2% of the code two or three times. That's still a pretty big savings and it keeps FOAM small and relatively simple.

We also optionally add type-checking (optional for JS, required for some other languages), which is a kind of invariant, and we'll probably add Eiffel-like design-by-contract to our method specifications at some point.


Followup Question:

I typically need to write form validation code twice -- once in JavaScript to be able to interactively highlight data entry errors in the UI, and then again on the back end to really guarantee that invariants are preserved and prevent malicious (or simply buggy) clients.  The duplication is painful and has all the obvious problems of redundancy, particularly as the model evolves. Let's consider the typical case where the front-end is written in JavaScript and the back-end is written in Java. In FOAM, does one write the form validation code once in some language-independent way or twice (once in JavaScript for the front-end, once in Java for the back end)?

Answer:
 
You might write it three times: in JS, Java, and Swift, or if you only have a JS front-end and Node.js backend or only a Java server and and Android client, then only once. We haven't found this painful. In the larger cross-platform apps we've written at Google, the code for all implementations is in the same model file, so the two implementations (Java and Swift, in one particular case) are right in the same file side-by-side and we divide the work by feature, not by platform as is typically done. This helps avoid drift. In the end, all that the developer is left to write is custom validation, business logic and view customization, all of the persistence, networking, syncing, caching, controllers, and view infrastructure is done for them. We do support a limited query/predicate language called mLang (modelled-language), which we use to target different database implementations transparently, but that isn't a general solution. We've thought of introducing FOAMScript, which would be a simple scripting language which we could compile to each of our target languages, since a lot of our business logic is very basic, but I think that trying to make that into a fully general solution would incur impedance mismatch, generality and performance issues. UNIX never tried to abstract away the final bit of assembly language you had to write for each new architecture. They were also happy to be a 98% solution. Trying to be a 100% solution is, I think, the goal that sinks a lot of systems.
