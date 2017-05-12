[__Zurück zu CSharp-XML-API__](https://github.com/DerDannyF/CSharp-XML-API)

__0. Vorbereitung__

Umsetzung in C#. Wir brauchen einen C#-Compiler. 

__linux:__ `sudo apt install mono-mcs`
__win7:__  .NET Framework

- Ein Verzeichnis angelegt.
- in das Verzeichnis müssen [`/cache`](https://drive.google.com/file/d/0B82ExpNWhsiCMnYxWTR0cTJaV2s/view?usp=sharing) und [`/cache2`](https://drive.google.com/file/d/0B82ExpNWhsiCWjFzUERPajdCNkk/view?usp=sharing)
- [filme.cs](https://github.com/DerDannyF/CSharp-XML-API/tree/master/4%20Filme) und [personen.cs](https://github.com/DerDannyF/CSharp-XML-API/tree/master/4%20Personen%20Xml) erstellen und den Scource reinkopieren oder runterladen.
- Internetverbindung (API) ist nur nötig wenn man cache selbst laden oder erweitern will und
- XML Datein (eine Kopie von __database_programmes.xml__ und __database_people.xml__)


__0.1.1. linux:__
- Compilieren mit `mcs main.cs`
- Ausführen mit `./main.exe`

__0.1.2. win7:__
-  .NET Framework installieren oder schauen ob schon installiert
- /Program Files (x86)/MSBuild/`14.0`/Bin  `je nach Version`
- Kopiere den Ordner /Bin ins Verzeichnis

![Screenshot](http://up.picr.de/29159586jk.png)


__0.1.3. Ausführen unter Win7 (youtube link)__


<a href='https://youtu.be/oe26inYZzuY' target='_blank'>![](http://up.picr.de/29158906oq.jpg)<a/>



__0.2. genutzte Namensräume__

- `using System;` System Namensraum
- `using System.Net;` WebClient, Uri
- `using System.Xml;` XmlDocument, Reader
- `using System.Collections.Generic;` Listen
- `using System.IO;` Zum schreiben von Dateien


[__Zurück zu CSharp-XML-API__](https://github.com/DerDannyF/CSharp-XML-API)