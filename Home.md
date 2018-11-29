# Wiki zur Evaluation an der FMI-Jena

## Einleitung

In diesem Wiki sollen Abläufe und Notizen zu der Evaluation an der Fakultät für Mathematik und Informatik niedergeschrieben werden.

## Grundlegender Ablauf

### Vorbereitung (sollte ca 6 Wochen nach Vorlesungsbeginn starten)

- [ ] [FSRe auf die Eval aufmerksam machen](1-vorbereitung#aufmerksam-machen)
- [ ] [Eval-Zeitraum festlegen](1-vorbereitung#eval\-zeitraum-festlegen)
- [ ] [Bögen besorgen](1-vorbereitung#boegen-besorgen)
- [ ] [Homepage vorbereiten](1-vorbereitung#homepage-vorbereiten)
- [ ] [FSRe über den Start informieren](1-vorbereitung#Informieren-zum-Start)
- [ ] [Dozenten informieren](1-vorbereitung#Dozenten-informieren)
- [ ] [Studenten informieren](1-vorbereitung#Studenten-informieren)
  - [ ] Plakat erstellen und austeilen
  - [ ] Email an Studenten senden (Braun)
- [ ] [FSR-Raum vorbereiten](1-vorbereitung#Raum-einrichten)
- [ ] [FSRe an Eval erinnern](1-vorbereitung#Erinnerungsmail)


## Organisation

- Für den Emailverkehr ist die `eval-fmi@uni-jena.de` Adresse angedacht.
- Es gibt folgende Orte, an denen gearbeitet werden kann
  - Der [Eval-Email-Account](https://webmail.uni-jena.de/) (wird für die Kommunikation mit Helfern, Dozenten und Externen verwendet)
  - Eval-Server (dieser hat seinen eigenen FRZ-Account auf dem FMI-Server)
    - ~/python/Python-3.6.4/python -m pip install um etwas zu installieren.
  - Eval-Dev-Server (Server, der für Development genutzt werden kann. Muss noch eingestellt werden)
    > Hier die versprochene Email. Ich würde gerne einen virtuellen Host haben.
    > Der Name soll eval-dev sein. Brauchst du noch etwas von mir?
    > hat länger gedauert als geplant, aber jetzt habt ihr
    > https://eval-dev.fmi.uni-jena.de/
    > welches mit
    > /webhome/eval-dev
    > verbunden ist.
    > Die Konfiguration von beiden VHosts ist identisch.
  - Die [Eval-Homepage](https://eval.fmi-jena.de) (wird verwendet, um die Eval zu organisieren und Ergebnisse einzutragen)
  - Der [PHP-Admin-Bereich für die Eval-Homepage](https://eval.fmi.uni-jena.de/phpmyadmin/) 
    - Auf die Heftkommetare kann mittels https://eval.fmi.uni-jena.de/heftkommentar.php?modulid=125 (125 ist die Modulnummer) direkt zugegriffen werden
    - funs beinhaltet alle Funktionen die Wichtig sind.

[//]: # (It’s a little bizarre, but it works with MacDown and Pandoc.)

```mermaid
gantt
  dateFormat  YY-MM-DD
  
  title Evaluation

  section Vorbereitung
    Vorbedingen erfüllen: crit, des1, 18-10-01, 14d
    Start des Semesters  :semStart, 18-10-15, 5d
    Zeitraum festlegen : plan, after semStart, 5d
    Friedolin crawlen : after semStart, 5d
    Vorb. 1: after plan, 7d 
    Verteilung  : crit, vert1, 18-11-12, 2w
    Vorb. 2  : vert2, after vert1, 5d
  
  section Durchführung
    Evaluation start : evalStart, 18-12-03,
    Evaluation  :crit, after evalStart, 2w
    Kom. abtip. :kom, after evalStart, 3w
  section Abschluss
    Auswerten : after kom, 1w 
    Zusamm. abtip. :after kom, 2w
    Abschluss : 1d
```

<div class="mermaid">
graph TD
  start(start der Eval)
  ende(Ende der Eval)
  start-->B
  start-->C
  subgraph durchführung
    B-->ende
    C-->ende
  end
</div>