# How to translate content in the application
## Translation how does it work 
### Dependencies

=> [i18n-js](https://github.com/fnando/i18n-js)

=> [react-native-localize](https://github.com/react-native-community/react-native-localize)

### import into your component page 
```
import I18n from "../../utils/i18n";

```
### Set your text as to be translated 
```
title: I18n.t("welcome","Welcome")
or in your render function : 
<Text>{I18n.t("welcome","Welcome")}</Text>
```

## Add your translation tag to traductions files 

### Structure of translation files
all traductions files are in the src/utils directory 

```
[tom@tom-desk utils]$ tree
.
├── i18n.js
├── locales
│   ├── en.js
│   ├── es.js
│   ├── fr.js
│   ├── it.js
│   └── pt.js
└── ReactotronConfig.js

```
=> i18n.js is the main traduction function that define languages to be translated and default language if the user language is not in the list.

=> en.js is the default english translation file and the referer file for other traduction files 

=> es.js is the espagnol one 

=> pt.js is the portuguese one 

=> fr.js is the french one 

=> it.js is the italian one 

### Example

=> en.js file 
```
export default {
  Welcome: "Welcome",
  Invite: "We invite you to explore a story.",
  Each_story: "Each story",
  discover: "has many walls to discover",
  Each_wall: "Each wall",
  reveal: "has many secrets to reveal",
  Enjoy: "Enjoy it",
  Press: "Press done to start"
};

```

=> French fr.js file 
```
export default {
  Welcome: "Bienvenue",
  Invite: "Nous vous invitons à explorer une histoire.",
  Each_story: "Chaque histoire",
  discover: "vous conduira de murs en murs",
  Each_wall: "Chaque mur",
  reveal: "a tant de secrets à révéler",
  Enjoy: "Amusez vous !",
  Press: "Appuyer sur terminé pour commencer"
};

```