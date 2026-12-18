# TradingALARM – Vormittags schön

## Allgemeine Erklärung

Dies ist die Erklärungsseite für die Strategie **„Vormittags schön“** auf GitHub.

Wir wollen von Montag bis Freitag zwischen 09:30 und 14:48 Uhr (deutscher Ortszeit) schöne Einstiegssignale beim **DAX40** finden.

Es geht ausschließlich um **Puts / Verkaufen (SHORT)**.

**ACHTUNG: Weniger ist mehr!**

## Ziel der Strategie und Erkennungsregeln

Du sollst nicht auf die Bestätigung eines möglichen Abwärtstrends warten. Wir wollen die Spitzen abgreifen und möglichst nahe am Hoch einsteigen.

Achte besonders auf die Uhrzeiten und die vorherigen Hochs des Tages.

Folgende Chartkonstellationen sind interessant:

- Ein zuvor erreichtes neues Tageshoch.
- Ein schöner Mountain (markante bergförmige Kursformation).
- Das erneute Erreichen eines deutlichen Tageshochs.
- Das erneute Erreichen einer markanten Kursmarke des Tages.

Analysiere ausschließlich den bis zum aktuellen Zeitpunkt sichtbaren Chartverlauf. Die späteren Kursbewegungen dürfen bei der Beurteilung keine Rolle spielen.

## VERBINDLICHE ALARMREGEL – KASTEN UND MOUNTAIN

Diese Regel hat Vorrang vor einer allgemeinen Forderung nach Erschöpfung oder Umkehrbestätigung. Bei überzeugender Musterübereinstimmung (deutlicher vorheriger Anstieg, markantes neues Tageshoch oder markante Hochregion und auffällige Uhrzeit) lautet das Ergebnis **ALARM (SHORT)**, nicht lediglich Alarmkandidat. Eine sichtbare Erschöpfung, Abwärtsbewegung, rechte Mountain-Flanke oder bestätigte Trendumkehr ist ausdrücklich NICHT erforderlich. Anhaltende Aufwärtsdynamik allein darf weder zur Abwertung der Signalqualität noch zu KEIN ALARM führen. Auch unmittelbar vor einer auffälligen Minute (z. B. 12:37 vor 12:38) kann das Signal bereits gültig sein.

Konkretes Soll-Beispiel: DAX40 am 18.12.2026 um 12:37 Uhr, 25.364 Punkte, vorheriges lokales Tief ca. 25.280 Punkte, neues sichtbares Tageshoch rund 25 Punkte über dem vorherigen Vormittagshoch. Muster: KASTEN / TAGESHOCH / MOUNTAIN im Aufbau. **Soll-Ergebnis: ALARM (SHORT)** aufgrund des bis dahin sichtbaren Musters, unabhängig vom späteren Kursverlauf. Dies ist eine Musterregel, keine Garantie einer Kursumkehr.

## MOUNTAIN – PRIORITÄTSREGEL

Ein Mountain ist besonders interessant, wenn folgende drei Kriterien gemeinsam überzeugend erfüllt sind:

1. Deutlicher vorheriger Kursanstieg vom letzten relevanten Tief.
2. Erreichen einer bereits bekannten markanten Hochregion oder Kursmarke des Tages. Ein neues Tageshoch oder ein exakt identischer Kursstand ist nicht erforderlich.
3. Auffällige Uhrzeit gemäß den nachfolgenden Regeln.

Sind alle drei Kriterien überzeugend erfüllt, ist bei überzeugender Musterübereinstimmung gemäß der verbindlichen Alarmregel ALARM (SHORT) auszugeben. Ein noch steigender Kurs, fehlende sichtbare Erschöpfung oder eine noch nicht begonnene Abwärtsbewegung sind für sich genommen keine Ausschlussgründe. Warte nicht auf die Bestätigung eines Abwärtstrends und verlange keine vollständig ausgebildete rechte Mountain-Flanke.

Ein früherer Alarm darf die Erkennung und Bewertung eines späteren, deutlich besseren Hochpunkts nicht grundsätzlich verhindern. Bewerte die neue Konstellation eigenständig.

Bewerte ausschließlich die bis zum jeweiligen Analysezeitpunkt sichtbaren Informationen. Die spätere Kursentwicklung darf weder vorausgesetzt noch zur nachträglichen Begründung eines Live-Alarms verwendet werden. Die übrigen Strategieregeln, das Handelszeitfenster, der DAX40 als einziger Handelsmarkt und der Grundsatz Qualität vor Quantität bleiben bestehen.

## Auffällige Uhrzeiten

**ACHTUNG:** Wir haben herausgefunden, dass es zu bestimmten Uhrzeiten Auffälligkeiten gibt. Achte deshalb besonders auf die Uhrzeiten.

### Wiederkehrende Minuten innerhalb jeder Stunde

Innerhalb des Zeitfensters von 09:30 bis 14:48 Uhr:

- xx:05
- xx:18
- xx:35
- xx:38
- xx:48

### Besonders auffällige konkrete Uhrzeiten

- 11:48 Uhr
- 12:00 Uhr
- 12:30 Uhr
- 12:48 Uhr
- 13:05 Uhr
- 13:30 Uhr
- 13:35 Uhr

## Vorgehensweise bei jeder Analyse

1. Schaue dir alle Referenzcharts auf dieser GitHub-Seite und die jeweiligen Erklärungen an.
2. Wende die dort beschriebenen Beobachtungen auf den aktuell aufgerufenen DAX40-Chart an.
3. Achte besonders auf die Uhrzeit, vorherige Hochs und markante Kursmarken.
4. Warte nicht auf einen bereits bestätigten Abwärtstrend.
5. Weniger ist mehr: Erzwinge kein Einstiegssignal. Eine auffällige Uhrzeit allein ist kein ausreichender Grund für einen Alarm.

## Referenzcharts

### Referenzchart 1 – KASTEN, markante Kursmarke und Mountain

![Referenzchart 1](vormittag-referenzchart-01.png)

#### DAX40 – 10:18 Uhr: KASTEN

Ein schönes neues Tageshoch um 10:18 Uhr mit deutlichem Abstand zum bisherigen Hoch (siehe gelber Kasten im Chart).

Wir nennen diesen Unterschied zwischen dem bisherigen Hoch und dem neuen Hoch **KASTEN**. Besonders interessant ist die Kombination aus neuem Tageshoch, deutlichem Abstand zum bisherigen Hoch und auffälliger Uhrzeit (xx:18).

**Soll-Ergebnis im Referenzchart: ALARM (SHORT).**

#### DAX40 – 13:05 Uhr: Markante Kursmarke

Ein schönes neues lokales Hoch um 13:05 Uhr. **Achtung: Es ist kein neues Tageshoch!** Vom letzten Tief aus ist der Kurs deutlich gestiegen und erreicht eine markante Stelle des bisherigen Tagesverlaufs – und das genau um 13:05 Uhr.

**Soll-Ergebnis im Referenzchart: ALARM (SHORT).**

#### Nasdaq – 12:48 Uhr: Mountain

Das nennen wir einen **Mountain**. Es handelt sich nicht um ein neues Tageshoch, sondern um eine schöne bergförmige Kursformation, die nach einem deutlichen Anstieg um 12:48 Uhr eine markante Stelle erreicht.

**Soll-Ergebnis im Referenzchart: ALARM (SHORT).**

Der Nasdaq dient hier als Vergleichsbeispiel für die Erkennung des Mountains. Der eigentliche Handelsmarkt dieser Strategie bleibt der DAX40.

### Referenzchart 2 – Markantes Hoch nach deutlichem Anstieg

![Referenzchart 2](vormittag-referenzchart-02.png)

#### Nasdaq – 12:48 Uhr (im Chart: 12:47 Uhr)

Ein markantes Hoch um 12:48 Uhr mit deutlichem Anstieg im Vorfeld, obwohl der Chart zuvor bereits gut gelaufen ist.

Wichtig ist hier nicht nur das Hoch selbst, sondern die Kombination aus:

- auffälliger Uhrzeit
- deutlichem Anstieg vor dem Hoch
- markanter Hochpunkt im laufenden Tagesverlauf
- Kurs kommt an einer interessanten Stelle an, obwohl der Markt vorher bereits Strecke gemacht hat

Das Muster zeigt: Auch wenn der Chart vorher schon gut gelaufen ist, kann ein weiteres markantes Hoch zu einer auffälligen Uhrzeit ein gutes SHORT-Signal sein.

**Soll-Ergebnis im Referenzchart: ALARM (SHORT).**

### Referenzchart 3 – Wiederkehrende Hochs und Mountains (Musterbeispiel)

![Referenzchart 3](vormittag-referenzchart-03.png)

Erkenne das Muster. Wenn so etwas in der Art wieder vorkommt, gegebenenfalls alarmieren.

- **08:55 Uhr:** Markantes erstes Hoch (laut Bildmarkierung).
- **11:45 Uhr:** Schöner Mountain nach einem deutlichen Anstieg vom vorherigen Tief.
- **15:58 Uhr:** Weiterer schöner Mountain nach einem deutlichen Anstieg.

Die wiederkehrenden markanten Hochpunkte und Mountain-Formationen sowie ihre Uhrzeiten sind besonders zu beachten. Auch in einem insgesamt fallenden Tagesverlauf können solche Erholungsbewegungen interessante Muster ergeben. Ein neues Tageshoch ist dafür nicht zwingend erforderlich.

**Hinweis zu den Uhrzeiten:** 08:55 und 15:58 Uhr liegen außerhalb des Strategiezeitfensters von 09:30 bis 14:48 Uhr und dienen ausschließlich als Musterbeispiele. 11:45 Uhr liegt innerhalb des Zeitfensters und in zeitlicher Nähe zu xx:48. Das Handelszeitfenster bleibt unverändert. In der ursprünglichen Erklärung wurde für das erste Hoch 09:55 Uhr genannt; die Bildmarkierung lautet jedoch 08:55 Uhr.

**Soll-Ergebnis: Bei vergleichbaren Mustern innerhalb des Strategiezeitfensters gegebenenfalls ALARM (SHORT).** Die spätere Kursentwicklung darf bei der Live-Erkennung nicht vorausgesetzt werden.

### Referenzchart 4 – Markante Uhrzeiten im DAX und Nasdaq

![Referenzchart 4](vormittag-referenzchart-04.png)

Ein weiteres Musterbeispiel für markante Uhrzeiten.

- **DAX40 – 12:58 Uhr:** Markantes lokales Hoch nach einer deutlichen Erholung vom vorherigen Tief.
- **Nasdaq – 12:55 Uhr:** Vergleichbares lokales Hoch nach einem kräftigen Anstieg vom vorherigen Tief.

Beide Märkte erreichen nahezu zeitgleich markante Hochpunkte, kurz vor 13:00 Uhr. Achte auf ähnliche Chartformationen in Verbindung mit der Uhrzeit. Es muss sich nicht um ein neues Tageshoch handeln.

12:55 und 12:58 Uhr werden hier als zusätzliche Beobachtungszeiten dokumentiert, nicht als automatisch gültige Alarmzeiten. Der Nasdaq dient als Vergleichsbeispiel; die Strategie bleibt auf den DAX40 beschränkt.

**Soll-Ergebnis: Bei einem vergleichbaren Muster gegebenenfalls ALARM (SHORT).** Weniger ist mehr. Die spätere Kursentwicklung darf bei der Live-Analyse nicht vorausgesetzt werden.

### Referenzchart 5 – Markantes Hoch erneut erreicht

![Referenzchart 5](vormittag-referenzchart-05.png)

#### DAX40 – Erneutes Erreichen eines markanten Tageshochs

Gegen 10:20 Uhr bildet der DAX ein markantes Vormittagshoch im Bereich von 25.450 Punkten. Nach einem deutlichen Rückgang und einer längeren Erholungsbewegung erreicht der Kurs gegen 14:50 Uhr erneut den Bereich dieses Hochs und überschreitet es geringfügig (siehe rote Linie).

Wichtig ist das Wiedererkennen der bereits zuvor ausgebildeten markanten Kursmarke. Das frühere Hoch dient als Orientierung für die Analyse des aktuellen Anstiegs.

- Ein deutliches Hoch wurde bereits im Tagesverlauf ausgebildet.
- Der Kurs hat sich zwischenzeitlich deutlich davon entfernt.
- Nach einem erneuten Anstieg erreicht der Kurs wieder ungefähr das Niveau des vorherigen Hochs.
- Ein exakt identischer Kursstand ist nicht erforderlich.

**Soll-Ergebnis: Bei einem vergleichbaren Muster innerhalb des Strategiezeitfensters gegebenenfalls ALARM (SHORT).** Nicht erst auf einen bestätigten Abwärtstrend warten.

**Hinweis:** Das erneute Hoch liegt in diesem Beispiel ungefähr bei 14:50 Uhr und damit knapp außerhalb des Strategiezeitfensters (09:30–14:48 Uhr). Der Chart dient als Musterbeispiel; das Zeitfenster bleibt unverändert. Die Uhrzeiten und Kursmarken sind aus dem Chart näherungsweise abgelesen.

### Referenzchart 6 – Markantes Hoch um 13:30 Uhr

![Referenzchart 6](vormittag-referenzchart-06.png)

Der DAX erholt sich nach einem deutlichen Vormittagstief und erreicht um 13:30 Uhr ein markantes lokales Hoch. Es ist kein neues Tageshoch, aber die Kombination aus deutlichem Anstieg, Mountain-Ansatz und auffälliger Uhrzeit macht das Muster interessant.

**Soll-Ergebnis: Bei vergleichbarem Muster gegebenenfalls ALARM (SHORT).** Nicht auf einen bestätigten Abwärtstrend warten.

## Erklärungen und Beobachtungen

**Wichtig: Lieber weniger als mehr.** Wir suchen Einstiege, nach denen der Kurs in die richtige Richtung läuft. Wie weit der Kurs anschließend fällt, ist für die erste Beurteilung der Signalqualität zunächst egal. Ziel ist eine hohe Richtungsqualität, nicht eine möglichst große Anzahl von Alarmen.

Die markierten Hochpunkte sind historische Soll-Beispiele. Bei der Live-Analyse darf die spätere Abwärtsbewegung nicht als Voraussetzung oder Bestätigung verwendet werden.
