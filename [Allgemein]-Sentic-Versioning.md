IoBroker verwendet Semantic Versioning, d.h. dass die Anhabung der Versionsnummern von Release in einer Art und Weise erfolgt aus der die Art der inhaltlichen Änderkung bzw. die Kompatibilität zu einer anderen Version erkennbar ist.

Konkret gilt:

Bei vorhandener Version MAJOR.MINOR.PATCH ist diese wie folgt zu erhöhen:

- die MAJOR Version bei einer inkompatiblen Änderung des Verhaltens
- die MINOR Version wenn neue Funktionen in einer aufwärtskompatiblen Art hinzugefügt werden
- die PATCH Version wenn ausschließlioch kompatible Fehlerbehungen erfolgen.

Details siehe [Semantic Versioning 2.0.0](https://semver.org/)

Ergänzende Beispiele:

- Änderung der unterstützten node.js Version erfordern minimal eine minor Release
- Neue States oder neue Interfacefunktionen erfordern minimal eine minor Release
- Wegfall von States oder Funktionalität erfordert eine major Release