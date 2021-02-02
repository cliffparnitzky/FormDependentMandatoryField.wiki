# Ein "nicht-Core" Widget kann nicht im Backend konfiguriert werden

Generell sind nur Widgets als abhängiges Pflichtfeld konfigurierbar, wenn mit ihnen beim Absenden des Formular auch Werte übertragen werden können.

Unter Umstände kann es aber notwendig sein, ein Widget explizit zu erlauben.

Dann muss man den Widget Typ im Array `$GLOBALS['TL_FDMF']['INCLUDED_WIDGET_TYPES']` registrieren.

z.B. `$GLOBALS['TL_FDMF']['INCLUDED_WIDGET_TYPES'][] = 'myWidget';`

# Ein Widget soll nicht konfigurierbatr sein (z.B. bei Installationsproblemen)

Generell sind nur Widgets als abhängiges Pflichtfeld konfigurierbar, wenn mit ihnen beim Absenden des Formular auch Werte übertragen werden können.

Unter Umständen soll dies aber nicht erlaubt werden bzw. muss umgangen werden, weil es Probleme z.B. bei der Installation gibt.

Dann muss man den Widget Typ im Array `$GLOBALS['TL_FDMF']['EXCLUDED_WIDGET_TYPES']` registrieren.

z.B. `$GLOBALS['TL_FDMF']['EXCLUDED_WIDGET_TYPES'][] = 'myWidget';`