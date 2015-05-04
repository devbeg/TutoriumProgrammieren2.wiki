# Messwerte

### Es sollen mehrere Klassen geschrieben werden, um Messwerte zu speichern und auszugeben. 

## A:
Entwickeln Sie die Klassen Messwert,Temperatur und TemperaturMessreihe, sowie ein Enum Skala.

### Die Klasse Messwert soll folgende Kriterien erfüllen:
•  Eine Klassenvariable anzahlMesswerte vom Typ int soll die Anzahl der Messwerte
festhalten.

•  Die Klasse soll die Datenfelder wert vom Typ double, messDatum vom Typ
GregorianCalendar sowie messwertID vom Typ UUID enthalten.

•  Die Klasse soll sich im Paket messdaten befinden.
 
•  Der Konstruktor soll nur für Klassen im Paket messdaten oder erbende Klassen aufrufbar sein.

•  Der Konstruktor soll als Übergabeparameter messwert vom Typ double und messDatum
   vom Typ GregorianCalendar erwarten

•  Eine angemesse Ausgabe durch überschreiben von ToString() 

•  Die Klasse soll das IMesswert Interface implementieren



### Das Enum Skala soll die Werte CELSIUS,KELVIN und FAHRENHEIT enthalten.


### Die Klass Temperatur soll von der Klasse Messwert erben und im paket temperaturmessung enthalten sein.
### Sie soll zusätzlich zu den geerbten Methoden und Felder der Oberklasse folgendes enthalten:

* Ein Feld skala vom Typ Skala (nur lesbar)
* Ein Feld isValidated vom Typ boolean (Les-/Schreibbar) 
* Überschreibung von ToString


Die Klasse TemperaturMessreihe wird von der Klasse Messreihe abgeleitet und
befindet sich im Paket temperaturmessung und implementiert das Interface ICloneable.

Überschreiben sie die geerbte Methode Object.clone um ein angemessenes Verhalten zu erzeugen.

Sie soll folgende Datenfelder und Methoden erhalten:
• Skala temperaturEinheit
  Gibt die verwendete Temperaturskala an, z. B. °C.

• public TemperaturMessreihe (int messwertAnzahl,
  Skala temperaturEinheit)
  Der Konstruktor soll die Anzahl der zu speichernden Messwerte und die zu verwendende
  Temperaturskala entgegennehmen.

•public void print()
  Die Methode soll die verwendete Temperaturskala (z. B. °C) und alle gespeicherten
  Messwerte auf der Konsole ausgeben. Sie stellt eine alternative zur ToString Methode dar.

Zu beachten: Die geerbte Methode von Messreihe addMesswert(double messwert, GregorianCalendar datum) muss in der Unterklasse implementiert werden. Da die Klasse Messwert aber nicht instanziierbar ist müssen Sie stattdessen die Klasse Temperatur, welche von Messwert eerbt, benutzen, um ihren Container zu füllen. Hierbei tritt das Liskovische Substitutionsprinzip ein!

## b)
### Entwickeln Sie die Klassen Umrechner

Die Klasse Umrechner befindet sich im Pakets tools im Unterpaket umrechnung
und enthält folgende Klassenmethoden:

•	float celsiusNachFahrenheit   (float celsius)
•	double fahrenheitNachCelsius   (float fahrenheit)
•	float fahreneinheitNachKelvin (float fahrenheit)
•	float KelvinNachFahreneinheit (float fahrenheit)
•	double Celcius (float fahrenheit)
•	double fahrenheitNachCelsius (float fahrenheit)

Formeln:
C = K - 273.15
K = C + 273.15
F = C x 1.8 + 32
C = (F - 32) ÷ 1.8


Schreiben sie eine Methode in ihrer Klasse TemperaturMessreihe, welche diesen Umrechner nutzt. 

## c)
### In der Vergangenheit blieben leider öfters Fehler in den Messungen oder Übertragungsfehler unentdeckt, was zu falschen Daten führte. 

### Deshalb soll eine Klasse MesswertPruefer eingeführt werden. Diese ist in das Tool Paket sinnvoll zu integrieren.
### Schreiben sie zuerst ein Interface, das Methodendeklarationen für folgende Kernanforderungen enthält.

Es sollen mindestens Folgende Kriterien geprüft werden
•	Lückenlose Messreihe, d.h. ohne plötzliche Leerstellen im Messwertecontainer 
•	Alle Werte in möglichen Bereich ihrer Skala. Die Grenzen sollen als Paramter übergeben werden.

### Implementieren sie im Anschluss die Klasse MesswertPruefung die IMesswertPruefung implementiert.

D)
Im Rahmen der Qualitätssicherung müssen alle mögliche Exceptions die auftreten können
-	Abgefangen
-	Angekündigt 
-	Durchgereicht
Werden.
 
### Entscheiden sie selbst welche Ausnahmen auftreten können und welche Maßnahmen für eine stabile Laufzeit am sinnvollsten sind und sichern sie ihren Code bestmöglich ab.

