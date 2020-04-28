Der bot kann Werte von Kopfwerten, Talenten & Zaubern eines Helden auslesen und entsprechende Proben automatisch gegen die einem Helden zugrunde liegenden Werte ablegen.

Dies Funktioniert dadurch, dass der `.check [Probenname] [?Erschwernis] [?Heldenname]` Befehl (siehe `bot/cogs/charAction.py`) sowohl explizit (3. (optionaler) Parameter) als auch implizit ueber den Discord _displayname_ des den Bot anschreibenden Nutzers auslesen kann.
Wenn kein Heldenname explizit angegeben ist liest der Bot automatisch den Display-namen des Nutzers aus und sucht nach einer im `chars/` Verzeichnis abgelegten Datei mit Namen `[displayname].yaml`. Gibt es eine solche, so liesst er fuer die Probe die Werte aus der Datei aus und verwendet diese zum Errechnen von (Miss-)Erfolg.
Behinderungs-einbussen auf bspw. koerperliche Talente werden automatisch basierend auf dem angegebenen BE-Wert eingerechnet.
Auf (Spezial-)Talente die der Held nicht kennt koennen keine Proben abgelegt werden.

Leerzeichen in Talent-Namen muessen mit "_" ersetzt werden.
Die Helden-Datei kann beliebig mit neuen Talenten, Zaubern etc. erweitert werden (Schreibweise muss einer unterstuetzten Schreibweise entsprechen).
Wichtiger Hinweis: Fuer einige Zauber- & Talent-Namen gibt es verschiedene Schreibweisen (bspw. "betoeren" & "betören"). Es koennen jeweils beide Varianten zum Hinterlegen der Werte verwendet werden, der Bot kann mit beiden umgehen.
Allerdings kann als Befehlt lediglich diese Schreibweise verwendet werden welche in der Heldendatei hinterlegt worden ist!! Wenn also bspw. "betoeren: 6" eingetragen wurde kann NICHT ".check betören -3" als Befehl an den Bot geschickt werden, nur ".check betoeren -3" wird den Wert korrekt aus der Helden-Datei lesen koennen!
Allgemein koennen die Schreibweisen beliebig kombiniert werden, solange der Befehl an den Bot die im Helden hinterlegte Schreibweise betreffen. Es koennen mehrere aliasse ("betoeren" = "betören") parallel in der gleichen Helden-Datei verwendet werden (besonders bei Zaubern um Verwirrung vorzubeugen interessant; "balsam" = "balsam_salabunde").

Dateien mit weiteren Informationen:
- 2 Beispiel-Helden (primaer DE- & primaer EN-Tastatur-Schreibweisen) befinden sich unter `dsa-discord-bot/chars/` im Code-Repository
- liste mit erlaubten Namen fuer Talente, Zaubern etc. befinden sich unter `dsa-discord-bot/assets/`
- Code zum Verarbeiten der Checks ist `dsa-discord-bot/bot/cogs/charAction.py`