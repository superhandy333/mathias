# Überblick ESTW

```mermaid
flowchart TD
    root["ESTW"]
    root --> estw3["estw3"]
    root --> signalPanel["SignalPanel"]
    root --> fmSimu["FmSimu"]
    root --> mqttviewer["mqttviewer"]

    classDef cpp fill:#fff2b3,stroke:#9a7b00,color:#000;
    classDef dotnet fill:#f8d7da,stroke:#b46b73,color:#000;
    class estw3 cpp;
    class signalPanel dotnet;
    class fmSimu dotnet;
    class mqttviewer cpp;
```

Legende:

- Gelbe Hinterlegung: C++
- Rötliche Hinterlegung: C#/Dotnet
