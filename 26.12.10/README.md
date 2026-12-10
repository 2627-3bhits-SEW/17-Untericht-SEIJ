# Software Design

Wie können wir dir Struktur von Software darstellen

-> mit UML

Unified Modelling Language
(deutsch: allgemeine Modellierungs Sprache)

Wir verwenden Marmaid

## Marmaid Intro
```mermaid
flowchart BT
A --> B
B --> C
```

Code-Block für Linux-Bash:
```bash
#lösche alles
sudo rm -rf /
#anzeigen lassen:
ls -l /
```

```python
def main() -> none:
    print("Hello Markdown")
main()
```


## UML Intro

Wir verwenden nun Klassendiagramme

```mermaid
---
classDiagram

A <|-- B
A <|-- C
```

Zugriffs-Modifikatoren (Access-Modifier):
```mermaid
---
title: Zugriffs-Modifikatoren (Access-Modifier)
---
classDiagram

class Zugriff{
    +public_variable : int
    +public_methode(ein_parameter : string) int
    -private_variable : float
    -private_methode() None
    #protected_variable : double
    #protected_methode(p1 : str,p2 : str) str
    ~package_variable : int
    ~package_methode() Null
    static_variable$ : int
    static_methode(whar : bool)$ bool
}
```

