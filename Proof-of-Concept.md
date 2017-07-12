## Proof of Concept

In diesem Proof of Concept geht es darum, dass wir eine valide Registrierung umsetzen. 
Schwerpunkte hierbei sind nicht die Eigenschaften wie Name, Email etc., sondern die IBAN-Nummer, welche eine bestimmte strikte Regel einhalten soll. Um dies umzusetzen haben wir das open-source Web Service OpenIban benutzt.

### Exit-Kriterium: 

In diesem Fall wird die eingegebene IBAN vom User per CheckIban Button überprüft. Falls dieser valide ist wird der Input Kasten Grün.

### Fail-Kriterium: 

Unsere Webanwendung wird keine Seite sein, in der unseriöse Leute sich registrieren, jedoch nie anmelden, sondern der User, also Caterer, wird  zwingend dazu aufgefordert ein gültige IBAN einzugeben, damit dieser zeigt, dass er  die tatsächliche Anwendung auch benutzen will. Falls er dies nicht tut, wird die Registrierung nicht erfolgen.

### Fallback-Kriterium: 

Falls der User eine richtige IBAN eingibt, jedoch dieser nicht-valide angezeigt wird, bieten wir als Lösungsansatz das Kontaktieren des Service an.