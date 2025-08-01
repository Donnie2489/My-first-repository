flowchart TD
    Start([Inicio])
    D1{"¿Se detecta caso extraordinario?"}
    C1["Plaga abundante → Fumigación"]
    C2["Grasa/exceso → Inspección buceo y reparación"]
    C3["Basura en exceso"]
    C4["Contaminación por E. coli/materia fecal"]
    C5["Moho u otros agentes contaminantes"]
    A2["Validar con evidencia fotográfica"]
    A3["Notificar a:<br/>55-15-66-28-08 / 56-52-09-13-95"]
    A4["Gerente suspende llenado de cisterna"]
    A5["Vaciar cisterna totalmente"]
    A6["Aplicar biocida grado sanitario"]
    A7["Tallar paredes y piso"]
    A8["Limpieza y desinfección final"]
    A9["Rellenar contenedor y restablecer servicio"]
    A10["Enviar reporte final y constancia<br/>con evidencia"]
    EndYes(["Fin: Servicio completado"])
    EndNo(["Fin: No aplica dragado profundo"])

    Start --> D1
    D1 -- Sí --> C1 & C2 & C3 & C4 & C5
    C1 & C2 & C3 & C4 & C5 --> A2 --> A3 --> A4 --> A5 --> A6 --> A7 --> A8 --> A9 --> A10 --> EndYes
    D1 -- No --> EndNo
