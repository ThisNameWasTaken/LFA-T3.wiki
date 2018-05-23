### Creare set de reguli
Pentru fiecare pereche _stare_sursa_ - _stare_destinatie_, in obiectul de reguli retinem, pentru fiecare _stare_destinatie_, toate elementele _starile sursa_ care duc la acea _destiantie_.

De exemplu pentru gramatica:<br/>
&nbsp;S → AB | BC <br/>
&nbsp;A → BA | a <br/>
&nbsp;B → CC | b <br/>
&nbsp;C → AB | a <br/>
<br/>
Avem urmatorul set de reguli: 
```js
const rules = {
    'a': ['A', 'C'],
    'b': ['B'],
    'AB': ['S', 'C'],
    'BC': ['S'],
    'BA': ['A'],
    'CC': ['B']
};
```

### Creare obiect CYK
Pentru a creea un obiect ```CYK ``` este nevoie de un set de reguli.
```js
const cyk = new CYK(rules);
```

### Verificarea unui cuvant
Pentru a verifica daca un cuvant apartine gramaticii date, exista metoda `checkWord()`.
```js
cyk.checkWord('baaba');
```

### Matrice CYK
Pentru a obtine matricea CYK, exista metoda `getMatrix()`.
```js
cyk.getMatrix('baaba');
```