---
<div align="center">

<img width="25%" height="25%" alt="image" src="https://github.com/user-attachments/assets/74b062d9-d723-4038-8efa-557384f9a8ba" />
<img width="25%" height="25%" alt="image" src="https://github.com/user-attachments/assets/02f2753f-8fdd-4952-97d3-4415d63b2716" />

</div>


```mermaid

classDiagram
    class Utente {
        Email: Email &lbrace;id&rbrace;
        Nome: Stringa
        Cognome: Stringa
        Telefono: Telefono
    }

```

<div align="center">

<img width="30%" height="30%" alt="image" src="https://github.com/user-attachments/assets/42ff6f11-f59a-4cbc-bbc3-71e2f5d3a3b7" />
<img width="30%" height="30%" alt="image" src="https://github.com/user-attachments/assets/19570ee4-3bb9-4764-b352-eb2e5ac7db1c" />

</div>

---

<div align="center">

<img width="15%" height="15%" alt="image" src="https://github.com/user-attachments/assets/66a8db92-d96d-4ac0-8b99-e91f92d61bb5" />
<img width="40%" height="40%" alt="image" src="https://github.com/user-attachments/assets/b8e8ac98-8d05-49ff-9f40-3ad87b36fe3e" />

</div>

```mermaid

classDiagram
    class Citta {
            Nome: Stringa
        }
    class Nazione {
            Nome: Stringa &lbrace;id&rbrace;
        }
    Citta "0...*" .. "1..1" Nazione : NazCit
```

---

<div align="center">

<img width="20%" height="20%" alt="Screenshot From 2026-05-06 16-49-41" src="https://github.com/user-attachments/assets/668e78a2-3f89-43b0-8543-71524e8e2d5f" />
<img width="25%" height="25%" alt="image" src="https://github.com/user-attachments/assets/02f2753f-8fdd-4952-97d3-4415d63b2716" />
<img width="486" height="158" alt="Screenshot From 2026-05-07 19-43-41" src="https://github.com/user-attachments/assets/432d17ff-88a8-4b74-82ee-a3ca13e02607" />


</div>

```mermaid

classDiagram
    class Utente {
        Email: Email &lbrace;id&rbrace;
        Nome: Stringa
        Cognome: Stringa
        Telefono: Telefono
    }
    class Gestore {
        CF: CodFis &lbrace;id&rbrace;
    }
    class Identificato {}
    Utente <|-- Gestore
    Gestore <|-- Identificato
```

<img width="30%" height="30%" alt="image" src="https://github.com/user-attachments/assets/42ff6f11-f59a-4cbc-bbc3-71e2f5d3a3b7" />
<img width="30%" height="30%" alt="image" src="https://github.com/user-attachments/assets/19570ee4-3bb9-4764-b352-eb2e5ac7db1c" />
<img width="35%" height="35%" alt="Screenshot From 2026-05-07 19-58-35" src="https://github.com/user-attachments/assets/c86cb6fb-2ff3-423d-9050-9832678e2595" />


---