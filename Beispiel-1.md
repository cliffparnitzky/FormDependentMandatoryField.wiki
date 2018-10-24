# Beispiel 1

## Szenario

### Es gibt ein Formular mit einer beliebigen Checkbox. Ist diese Checkbox nicht selektiert (default) wird darunter ein Textfeld "Versicherungsnummer" angezeigt. Das Feld ist als Pflichtfeld markiert.

![](https://raw.githubusercontent.com/cliffparnitzky/FormDependentMandatoryField/docs/wiki/example%201/ConditionalForm%20-%20001.jpg)

### Es wird beim Absenden des Formulars korrekt validiert (d.h. wenn es leer ist, wird ein Fehler gemeldet.)

![](https://raw.githubusercontent.com/cliffparnitzky/FormDependentMandatoryField/docs/wiki/example%201/ConditionalForm%20-%20002.jpg)

### Wird die Checkbox nun selektiert, wird das Feld "Versicherungsnummer" ausgeblendet. Dafür sind nun die Felder "Geburtsname" und "Geburtsort" sichtbar. Diese sind wieder als Pflichtfelder markiert.

![](https://raw.githubusercontent.com/cliffparnitzky/FormDependentMandatoryField/docs/wiki/example%201/ConditionalForm%20-%20003.jpg)

### Nach dem Absenden werden die Felder korrekt validiert (d.h. wenn sie leer sind, wird dies per Fehler gemeldet.) Das leere Feld "Versicherungsnummer" wird nicht als fehlerhaft gemeldet.

![](https://raw.githubusercontent.com/cliffparnitzky/FormDependentMandatoryField/docs/wiki/example%201/ConditionalForm%20-%20004.jpg)

## Komponenten

### Benötigt wird:

- cliffparnitzky/form-dependent-mandatory-field
- terminal42/contao-conditionalformfields

## Konfiguration

### Wichtig für die Formulareinstellungen

Es ist wichtig die HTML5 Validierung im Formular zu deaktiviert, da sonst immer erst die "Browserseitige Validierung" durchgeführt wird und danach erst die "Serverseitige". Die Validierung von Pflichtfeldern und Abhängigen Pflichtfelden verhält sich dann gleich.

### Der Grundsätzlich Aufbau des Formulars sieht wie folgt aus:

![](https://raw.githubusercontent.com/cliffparnitzky/FormDependentMandatoryField/docs/wiki/example%201/ConditionalForm%20-%20005.jpg)

### Die Checkbox ist wie folgt zu konfigurieren (Feldname, Wert und Bezeichnung sind frei wählbar ... die Wert müssen gemerkt werden, da sie später weiter verwendet werden):

![](https://raw.githubusercontent.com/cliffparnitzky/FormDependentMandatoryField/docs/wiki/example%201/ConditionalForm%20-%20006.jpg)

### Mit dem 1. Fieldset definiert man den Container aller Felder, die zu sehen sind wenn die Checkbox nicht selektiert ist:

![](https://raw.githubusercontent.com/cliffparnitzky/FormDependentMandatoryField/docs/wiki/example%201/ConditionalForm%20-%20007.jpg)

### Um die Felder im 1. Fieldset als Pflichtfeld zu markieren, wenn die Checkbox nicht selektiert ist, nutzt man folgende Konfiguration:

![](https://raw.githubusercontent.com/cliffparnitzky/FormDependentMandatoryField/docs/wiki/example%201/ConditionalForm%20-%20008.jpg)

### Mit dem 2. Fieldset definiert man den Container aller Felder, die zu sehen sind wenn die Checkbox selektiert ist:

![](https://raw.githubusercontent.com/cliffparnitzky/FormDependentMandatoryField/docs/wiki/example%201/ConditionalForm%20-%20009.jpg)

### Um die Felder im 2. Fieldset als Pflichtfeld zu markieren, wenn die Checkbox selektiert ist, nutzt man folgende Konfiguration:

![](https://raw.githubusercontent.com/cliffparnitzky/FormDependentMandatoryField/docs/wiki/example%201/ConditionalForm%20-%20010.jpg)