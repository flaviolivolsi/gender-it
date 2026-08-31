

# gender-it

Guess the gender of an italian name

### Usage
```javascript
var gender_it = require('gender-it')

gender_it.guess('Giacomo')
// => 'm'
gender_it.guess('Chiara')
// => 'f'
gender_it.guess('Voldemort')
// => undefined
```

The input name is trimmed and lowercased before lookup.

### Author
[Flavio Li Volsi](https://facebook.com/flaviolivolsi)

flavio.livolsi@gmail.com

### Credits
Thanks to [Emiliano Negri](https://facebook.com/negri.emiliano) for the database conversion to JSON
