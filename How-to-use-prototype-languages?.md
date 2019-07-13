Because the demonstration web are refactoring, I have no page to show you how to use this prototype, so I write the Wiki for **temporary**.

# Installation

Using with [NPM](https://www.npmjs.com/):

     $ npm install --save @blacktoolbox/prototype-languages

     // using ES6 modules
     import Language, { initializer } from '@blacktoolbox/prototype-languages';

     // using CommonJS modules
     var Language= require('@blacktoolbox/prototype-languages');
     var initializer = require('@blacktoolbox/prototype-languages').initializer ;

# Application

## General
There are two part we need to import firstly, Language and initializer.

     // import
     import Language, { initializer } from '@blacktoolbox/prototype-languages';

### Initializer
Before to use, we have to initializer. The input is an Array and the structure of each entry is { index: '', label: '', dictionary: {...} } as each language.

     initializer([
         { index: 'en_US', label: 'US', dictionary: {'text': 'test %1, test%2, test %1'} },
         { index: 'zh_TW', label: 'Taiwan', dictionary: {'text': '測試 %1, 測試%2, 測試 %1'} }
     ])
> After v1.1.0, it is supported to use nest-structure dictionary which means we can defined like:
```
dictionary: {
  'a':{
    'aa': {
      'aaa': 'AAA',
      'aab': 'AAB'
    }
  },
  'b': {
    'ba': 'BA'
  }
}
```
> Then, languages.translate('a.aa.aaa') will be 'AAA' and languages.translate('b.ba') will be 'BA'. And while can not finding its string, it will response the key path as our input.

### Translate
And then we can begin to use after to new a instance from Language. The default language is the first in the initializerconfig
     const languages = new Language();

Then, we have some hooks inside the Language:

- languages.menu();

  // To list out the menu of languages, for you can render a language list as a selector likely.

- languages.get(); 

  // To get the current language.

- languages.set(languageIndex);

  // To set new language Index as current language. Do not forget to update rendering, and then all translate() will be with the new setting.

- languages.translate(stringIndex, repacement);

  // To translate string by the current language. 

>
>   For example: text is the index of 'test %1, test%2, test %1'; 
>
>   Then %1, %2 are the target we want to replace by 'abc' and 'xyz'; 
>
>   The repacement will be defined as {'%1': 'abc', '%2': 'xyz'}; 
>
>   After translate, we will get 'test abc, testxyz, test abc'.
>

## with Framework

### React
With react, we just need to config at the beginning. And make sure page will be re-rendered while changing the language.

### Vue
With Vue, we can add in prototype of Vue as directive.

     function languagePlugin (Vue) {
         Vue.prototype.$btbLang = Vue.$btbLang = new Language();
     }

Init the language with initializer before we execute Vue.use(languagePlugin). Same as React, make sure page will be re-rendered while changing the language.