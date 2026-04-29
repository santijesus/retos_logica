```mermaid 
flowchart TD
    %% Nodos principales
    Inicio([INICIO]) --> LeerN[/Leer N <br/> N = 5/]
    
    LeerN --> Init[pasos_totales = 0 <br/> giros_izquierda = 0 <br/> giros_derecha = 0 <br/> i = 1]
    
    %% Punto de retorno del bucle
    PuntoRetorno(( ))
    Init --> PuntoRetorno
    PuntoRetorno --> Condicion{¿i <= N? <br/> i <= 5}

    %% Camino del NO
    Condicion -- No --> Mostrar[/Mostrar resultados <br/> Pasos totales: 18 <br/> Giros izquierda: 1 <br/> Giros derecha: 1/]
    Mostrar --> Fin([FIN])

    %% Camino del SÍ
    Condicion -- Sí --> LeerInst[Leer instrucción i <br/> 1. AVANZA 10 <br/> 2. GIRA DERECHA <br/> 3. AVANZA 5 <br/> 4. GIRA IZQUIERDA <br/> 5. AVANZA 3]
    
    LeerInst --> EsAvanza{¿Empieza con <br/> 'AVANZA'?}
    
    EsAvanza -- Sí --> ExtraerX[Extraer X y <br/> sumar a <br/> pasos_totales]
    EsAvanza -- No --> EsIzquierda{¿Es 'GIRA <br/> IZQUIERDA'?}
    
    ExtraerX --> IncI[i = i + 1]
    
    EsIzquierda -- Sí --> SumIzquierda[giros_izquierda = <br/> giros_izquierda + 1]
    EsIzquierda -- No --> EsDerecha{¿Es 'GIRA <br/> DERECHA'?}
    
    SumIzquierda --> IncI
    
    EsDerecha -- Sí --> SumDerecha[giros_derecha = <br/> giros_derecha + 1]
    EsDerecha -- No --> IncI
    
    SumDerecha --> IncI
    
    %% Retorno al bucle
    IncI --> PuntoRetorno

    %% Estilos (Colores similares a tu imagen)
    style Inicio fill:#e1f5fe,stroke:#01579b
    style Fin fill:#e1f5fe,stroke:#01579b
    style LeerN fill:#e1f5fe,stroke:#01579b
    style Mostrar fill:#e1f5fe,stroke:#01579b
    style LeerInst fill:#e1f5fe,stroke:#01579b
    style Condicion fill:#ffebee,stroke:#c62828
    style EsAvanza fill:#ffebee,stroke:#c62828
    style EsIzquierda fill:#ffebee,stroke:#c62828
    style EsDerecha fill:#ffebee,stroke:#c62828
    style Init fill:#fff9c4,stroke:#fbc02d
    style ExtraerX fill:#fff9c4,stroke:#fbc02d
    style SumIzquierda fill:#fff9c4,stroke:#fbc02d
    style SumDerecha fill:#fff9c4,stroke:#fbc02d
    style IncI fill:#fff9c4,stroke:#fbc02d
```
