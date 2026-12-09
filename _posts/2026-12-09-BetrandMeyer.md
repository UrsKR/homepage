---
title: Betrand Meyer bei Einfach Gelöst
date:   2026-12-09 12:30 +0100
tags: german agile code ai podcast
---
# Technik streikt, Erkenntnisse bleiben – Mein Gespräch mit Prof. Bertrand Meyer

Hallo zusammen, hier ist Urs und das ist Einfach Gelöst – der Blogpost. 
Mitte des Jahres hatte ich eine ganz besondere [Podcast-Folge](https://www.it-agile.de/podcast) geplant. Zu Gast war ein  Vordenker der Softwareentwicklung: [Professor Bertrand Meyer](https://bertrandmeyer.com/). Er ist der Erfinder der Programmiersprache Eiffel, Vordenker des Design by Contract, ein strukturierter Kritiker agiler Methoden und Inhaber des berühmten Lehrstuhls an der ETH Zürich in der direkten Nachfolge von Niklaus Wirth.

Jedoch: Die Technik hat gestreikt. Anstatt euch wie gewohnt das Audio zu präsentieren, schreibe ich über unser Gespräch.  
Danke an [Stefan Roock](https://stefanroock.wordpress.com/), der mich dazu ermutigt hat, die Notizen endlich zu veröffentlichen.

## Agilität: Licht, Schatten und "Closed Windows"

Nachdem wir über seine Laufbahn zwischen akademischer Forschung und privatwirtschaftlicher Softwareentwicklung in den USA und Europa sprachen, haben wir uns dem ersten kontroversen Thema zugewandt: Agilität.

Wer Meyers Buch Agile! aus dem Jahr 2014 kennt, weiß, dass er ein scharfer und fundierter Kritiker ist. Er sieht durchaus das Licht – vor allem den starken Fokus auf kontinuierliches Testen und Absichern. Doch wo Licht ist, ist auch Schatten. Meyer bemängelt die oft fehlende Berücksichtigung etablierter Ingenieurspraktiken. Besonders die Zuverlässigkeit leidet seiner Ansicht nach unter dem oft zitierten Mantra (er bezog sich hier auf Kent Beck), dass in agilen Projekten entweder Zeit oder Umfang gewährleistet werden können.

Für Meyer ist Zuverlässigkeit kein Zufall. Sie erfordert Wiederverwendung – idealerweise aus einer gut gepflegten "Schatzkiste" von Komponenten früherer Projekte –, die passenden Werkzeuge und eine durchdachte, erweiterbare Architektur.

Eine spezielle agile Praxis lobte Meyer: die "Closed Window"-Regel. Sie besagt, dass die Ziele eines einmal gestarteten Sprints (oder einer Iteration) nicht mehr verändert werden dürfen – "ganz egal, ob der Papst oder der König fragen", wie Meyer es treffend formulierte. Solange die Entwicklungszyklen kurz sind, erleichtert der Fokus die Arbeit der Entwickler enorm. Diese Regel erzieht Führungskräfte, zwingt zu Besinnungszeit vor dem nächsten Sprint und ermahnt die Entwickler, sich gegenüber dem Management zu behaupten.

## Objekte: Von Kapitalismus bis Platon

Unser zweites großes Thema war die objektorientierte Entwicklung. 
"OO succeeded", stellte Meyer rundheraus fest, "OO hat gewonnen." Dass das passieren würde, war anfangs keineswegs sicher, da die Objektorientierung eine völlig eigene Denkweise verlangt. Bis heute, so Meyer, werden Konzepte wie Vererbung in Sprachen und in der praktischen Anwendung oft noch falsch verstanden oder fehlerhaft eingesetzt. Doch die Vorteile, insbesondere die Klarheit, die Objekte für Programmstrukturen, Architektur und Modularisierung bringen, wiegen dieses Manko mehr als auf.

Spannend war Meyers philosophischer Blick auf Objekte: Er bezeichnete die OO-Sichtweise zunächst als fast "kapitalistisch". Man betrachtet ein Ding nur unter der Prämisse, was man damit machen kann und wofür es nützlich ist; die "inneren Werte" werden vernachlässigt. Im Laufe unseres Gesprächs stellten wir dem das platonische Ideal gegenüber: Das Objekt trägt im Inneren nur sein pures Bild, das reine Modell. Alle weiteren Fragen, wie Darstellung oder die Verknüpfung mit anderen Systemen, geschehen strikt isoliert an anderer Stelle.

## KI: Dirigent und Taxifahrer

Natürlich durfte auch Künstliche Intelligenz nicht fehlen. Wird KI den Softwareentwickler ersetzen? Meyer ist überzeugt: Die Grundlagen verändern sich nicht. Coding macht nur einen kleinen Teil der Entwicklungsarbeit aus, weshalb die Rolle des Software-Engineers im Großen und Ganzen bestehen bleibt.

Was sich jedoch massiv verschieben wird, sind die Schwerpunkte. Wenn Code auf Knopfdruck generiert wird, steigen die Anforderungen an das Anforderungsmanagement und an die Verifikation enorm. Die Rolle des Entwicklers könnte sich zu der eines Dirigenten wandeln, der souverän Agenten für Code, Requirements, Architektur und Verifikation  orchestriert. 
Der dafür nötige Erfahrungsgrad sei allerdings hoch, und wie in diesem Bild die Ausbildung der Softwareentwickler aussehen werde, wusste auch Meyer nicht zu sagen.

Zu meiner Überraschung verwarf Meyer eine Analogie, die ich anderswo gehört habe: Der Schritt zur generativen KI sei nicht vergleichbar mit dem historischen Schritt von Assembler zu Hochsprachen. 
Meyer unterscheidet beim technischen Fortschritt zwei Klassen:

    Ausgleichende Fortschritt: Wie GPS für Taxifahrer. Es hebt Laien auf das Niveau von Experten.

    Verstärkende Fortschritt: Dieser macht zwar jeden etwas besser, verstärkt die Fähigkeiten von Experten aber ungleich mehr.

In diese zweite Klasse ordnet Meyer die generative KI ein. Ein Laie, der ein Problem mit KI-generierter Software lösen will, ist beim ersten komplexeren Fehler hilflos. Wer seine Selbstständigkeit bewahren will, muss zwingend ein tiefes Verständnis der Prinzipien und Muster mitbringen.

## Die Zukunft: Beweise automatisieren, KI-Training monetarisieren

KI ist nicht nur ein Gesprächsthema, sondern prägt auch Meyers aktuelle Arbeit. Verträge (Contracts), Korrektheit und mathematische Beweise von Software sind seit jeher sein Steckenpferd. Dank jüngerer Doktorarbeiten und KI sieht er sich heute seinem Traum näher denn je, diese komplexen Verifikationsschritte vollständig zu automatisieren. Seine Sprache [Eiffel](https://eiffel.com) und das Werkzeug [AutoProof](https://autoproof.org) zeigen bereits, wie.

Darüber hinaus treibt ihn ein wirtschaftliches und ethisches Problem an: die Verwertung öffentlicher Inhalte durch KI-Modelle. KI-Modelle saugen Inhalte zum Training ab, aber bringen den Urhebern keinen Traffic und keine Einnahmen zurück. 
Um diesen verkehrten Anreizen entgegenzuwirken, hat Meyer mit dem Team von [Recognyze](https://recognyze.ai) ein Werkzeug entwickelt. Es erkennt KI-Zugriffe und hilft dabei, diese zu monetarisieren. So bleibt es für Erschaffer attraktiv, Neues zu produzieren, und für KI-Modelle gibt es weiterhin hochwertiges Trainingsmaterial.

## Fazit

Es war ein Gespräch mit Nuancen und tiefen Einblicken.
Ich danke Prof. Meyer herzlich für seine Zeit. 
Euch hätte ich gerne die echte Aufzeichnung ins Ohr gegeben – aber ich hoffe, dieser Artikel konnte euch zumindest den Kern unseres Austauschs vermitteln.

Bis zum nächsten Mal bei Einfach gelöst!