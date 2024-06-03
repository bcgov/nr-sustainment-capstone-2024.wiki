## Nutrinent Management Program Calculator Flowchart

##### This is a high level flowchart for the complete calculation of nutrients to be added for *Berry crops in Vancouver Island*

NMP Calculator: 
https://nmp.apps.nrs.gov.bc.ca/

<!--WORK IN PROGRESS-->

```mermaid
flowchart TD
    A[Load file] -->|No| B[Farm Information]
    B --> |Horticultures/Berries in Vancouver Island| C{Fields and Soil}
    C --> |Add Field| E[Field Details] --> C
    C --> F[Next]

    F --> G{Soil Tests}
    G --> H[Select Test] 
    H --> I[Add Results]
    I --> J[Soil Test Details]
    G --> K[Next]

    K --> L{Crop List}
    L --> |Add crop| M[Crop Details] 
    M --> Y3{Calculate} --> M
    Y3 --> N[Add to field] --> 
    L --> O[Next]

    O --> P(Manure and Compost)
    P --> Q{Manure and Imports}
    Q -->|Add Material| S[Material Details]
    Q --> T[Next]
    T --> U{Nutrient Analysis}
    U --> |Add Analysis| V[Analysis Details]
    U --> X[Next]

    X --> Y(Calculate Nutrients)
    Y --> Z{Field List}
    Z --> A1{Field A}
    Z --> B1{Field B}
    Z --> C1{Field C}

    A1 --> |Add Manure| D1[Manure Details] 
    D1 --> G1{Calculate} --> D1
    G1 --> Z1[Add to Field]

    A1 --> |Add Fertilizer| E1[Fertilizer Details] 
    E1 --> H1{Calculate} --> E1
    H1 --> A2[Add to Field]
    
    
    A1 --> |Add Other| F1[Other Details]
    F1 --> B2[Add to Field]

    Y --> Z2[Next]
    Z2 --> Y1(Reporting)
    Y1 --> Y2[Export Report]

  ```