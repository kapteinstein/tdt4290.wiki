Prosjektet kundestyrt-rms gir et forslag på et grunnleggende Form Management System (FMS) som kan videreutvikles til et ferdig produkt NTNUI kan bruke i sitt Medlemssystem.

All ny funksjonalitet er tilgjengelig under "Skjema" fanen i hovedmenyen. Modulen er konstruert med tanke på at skjemaer er mer tilknyttet personer enn grupper og menyen er derfor lagt til hovedmenyen i stedet for gjennom gruppesiden. Dette kan endres på gjennom menybar-templaten. 

FMS fokuserer på gjenbrukbarhet og abstraksjon av skjema. Klassen ```AbstractFormModel``` definert i ```apps/forms/models/abstract_form_model.py``` er essensiell. Denne klassen definerer felter alle skjemaene skal inneholde og er den klassen alle spesefikke skjemaklasser arver fra. Formene er knyttet til en spesifikk modell. Se diagrammet under for en ide om hvordan det er tenkt. 

```
                         _______________________
                         |                     |
                         |   Abstract Model    |
                         -----------------------
                                   ||
                                   ||
                                 /----\
                                 | D  |
             .___________________/-|--\_______________________.
             |                     |                          |
     ________|________    _________|___________       ________|________
     | Trustee Model |    | BoardChange Model |  ...  | Trainer Model |
     -----------------    ---------------------       -----------------
            /\                    /\                         /\
             |                     |                          |
             |           ER-model (for the database)          |
       ##############################################################
             |        Forms (not part of the database)        |
             |                     |                          |
             |                     |                          |
            \/                    \/                         \/
     _________________    _____________________       _________________
     | Trustee Form  |    | BoardChange Form  |  ...  | Trainer Form  |
     -----------------    ---------------------       -----------------
```

For et spesifikt eksempel, se ```apps/forms/models/coach_form_model.py```. Alle nye skjema følger dette mønsteret:
1. opprett en ny model som arver fra ```AbstractFormModel```.
2. Definer felter unikt for det spesifikke skjemaet
3. spesifiser variablene:
  - ```form_name```
  - ```form_slug```
  - ```required_sign_type```: 
                0 -> low. (password level of authentication)
                1 -> high. (paper signature or BankID)
  - ```actions```: array av actions som vil skje etter at formet er opprettet og modifisert. Tilgjengelige actions er: notify_signers (send en mail til mottaker etter at skjemaet er opprettet), notify_owners (send mail til form-oppretter etter at skjemaet er signert).

4. opprett en ny form som arver fra ```forms.ModelForm```.
5. i Meta-klassen, spesifiser modellen og feltene som skal fylles ut av signerer.

Signering med passord er implementert, men høyere grads signering er ikke. Tanken er at denne funksjonaliteten kan knyttes inn i signerings-viewet: ```apps/forms/views/sign.py```
```
        if sign_level == 1:
            return HttpResponse('paper signature or BankID required')
```

