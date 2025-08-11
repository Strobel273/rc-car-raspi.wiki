## Namenskonventionen
- **Klassen und Methoden:** PascalCase, z.B. `ClassName`
- **Interfaces:** IPascalCase, z.B. `IClassName`
- **Variablen und Felder:** camelCase, z.B. `testVariable`

## Formatierung
- **Einrücken:** 4 Leerzeichen = 1 Tab

## Lesbarkeit
- **Sprechende Namen:** Selbsterklärende Variablen-und Klassennamen. Nicht `Name`, sondern `GetNameFromUser`
- **Schachtelung:** Versuchen, die Schachtelung so gering wie möglich zu halten
- **Leerzeile:** Trennung zwischen logischen Codeblöcken

## Struktur
- **Eine Aufgabe pro Methode:** Jede Methode hat genau eine Aufgabe
- **Zugriffsmodifizierer:** Immer explizit setzen (private, public, etc.)

## Kommentare
- **Erklärung:** Nicht **wie** etwas gemacht wird, sondern **warum** es so gemacht wird. Dabei sollten sie klar, prägnant und in ganzen Sätzen formuliert sein
- **Offensichtliches vermeiden:** z.B. `//add 1 to counter` bei `counter++`
- **Bei Methoden:** Verwendung von XML-Dokumentation. <br>
Summary, param und returns sind nur erforderlich, wenn die Funktion nicht selbsterklärend ist oder Übergabeparameter bestimmte Wertebereiche erfordern.<br>
Beispiel:
```
C#
        /// <summary>
        /// Adds two integers and returns the result.
        /// </summary>
        /// <param name="a">The first integer to add.</param>
        /// <param name="b">The second integer to add.</param>
        /// <returns>The sum of the two integers.</returns>
        public int Add(int a, int b)
        {
            return a + b;
        }

Python
    def add(a: int, b: int) -> int:
        """
        Adds two integers and returns the result.

        :param a: The first integer to add.
        :type a: int
        :param b: The second integer to add.
        :type b: int
        :return: The sum of the two integers.
        :rtype: int
        """
        return a + b

```

## Versionsverwaltung
- **Feature-Branches:** Für jede neue Funktion oder Änderung wird ein separater Feature-Branch erstellt. Der Branch-Name sollte das zu lösende Feature oder Problem beschreiben, z. B. `feature/camera-tilt` oder `bugfix/app-does-not-start`
- **Nicht auf Main mergen:** PRs sind immer mit mindestens einem Reviewer notwendig

## Bughandling
- **Issue erstellen:** Beschreibung soll das beobachtete, sowie das erwartete Verhalten enthalten
- **Label hinzufügen:** Passendes Label zum Issue hinzufügen