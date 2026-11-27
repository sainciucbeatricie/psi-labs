# Medium-Level Design – Mesageria privată VibeSpace

## 1. Scop și limite

Mesageria privată permite comunicarea dintre utilizatorii autentificați ai rețelei sociale VibeSpace.

Funcționalitatea include:

- Trimiterea și primirea mesajelor text;
- Trimiterea fotografiilor;
- Trimiterea mesajelor vocale;
- Vizualizarea conversațiilor;
- Răspunsuri și reacții la mesaje;
- Indicatorul de scriere;
- Evidența mesajelor necitite.

Proiectarea detaliată se concentrează pe trimiterea, primirea și salvarea mesajelor text.

Fotografiile și mesajele vocale sunt extensii ale acestei funcționalități. Apelurile audio, apelurile video și conversațiile de grup nu sunt incluse.

Este necesară o proiectare separată deoarece mesageria implică mai mulți utilizatori, date private, validări și tratarea erorilor de comunicare.

## 2. Componente și interacțiuni

```mermaid
flowchart LR
    A["Utilizator A"] --> F["Frontend React"]
    B["Utilizator B"] --> F
    F -->|"Cereri HTTP / JSON"| API["Backend PHP API"]
    API --> V["Verificare autentificare și acces"]
    V --> DB[("MySQL")]
    API --> FS[("Stocare fișiere media")]
```

| Componentă | Rol |
|---|---|
| Utilizator A | Trimite mesajul |
| Utilizator B | Primește mesajul |
| Frontend React | Afișează conversația |
| Backend PHP API | Validează și procesează cererile |
| Modul de autentificare | Identifică utilizatorul |
| MySQL | Salvează mesajele și starea lor |
| Stocare media | Păstrează fotografiile și fișierele audio |

Backend-ul verifică identitatea utilizatorului înainte de fiecare operație privată.

## 3. Modelul de date

### 3.1. Entitatea Message

| Câmp | Tip logic | Descriere |
|---|---|---|
| id | Identificator | ID unic al mesajului |
| sender_id | Identificator | Utilizatorul care trimite |
| receiver_id | Identificator | Utilizatorul care primește |
| client_message_id | UUID | Identificator generat de client |
| content | Text | Conținutul mesajului |
| reply_to_id | Identificator opțional | Mesajul la care se răspunde |
| created_at | Dată și oră | Momentul salvării |
| read_at | Dată și oră opțională | Momentul citirii |

### 3.2. Entitatea MessageAttachment

| Câmp | Tip logic | Descriere |
|---|---|---|
| id | Identificator | ID unic al atașamentului |
| message_id | Identificator | Mesajul asociat |
| type | Text | image sau audio |
| file_path | Text | Referință internă către fișier |
| created_at | Dată și oră | Momentul salvării |

### 3.3. Diagrama ER

```mermaid
erDiagram
    USER ||--o{ MESSAGE : trimite
    USER ||--o{ MESSAGE : primeste
    MESSAGE ||--o{ MESSAGE_ATTACHMENT : contine
    MESSAGE o|--o{ MESSAGE : raspunsuri

    USER {
        int id PK
        string username
        string email
    }

    MESSAGE {
        int id PK
        int sender_id FK
        int receiver_id FK
        string client_message_id
        text content
        int reply_to_id FK
        datetime created_at
        datetime read_at
    }

    MESSAGE_ATTACHMENT {
        int id PK
        int message_id FK
        string type
        string file_path
        datetime created_at
    }
```

### 3.4. Reguli de validare și acces

- Expeditorul și destinatarul trebuie să existe.
- Expeditorul este identificat din autentificare, nu din corpul cererii.
- Un mesaj text nu poate fi gol.
- Lungimea propusă pentru un mesaj text este de maximum 2.000 de caractere.
- Se pot trimite maximum 5 fotografii într-un mesaj.
- Un mesaj poate conține text sau atașamente.
- Doar expeditorul și destinatarul pot accesa conversația.
- Doar destinatarul poate marca mesajul ca citit.
- Un răspuns trebuie să facă referire la un mesaj din aceeași conversație.
- Data salvării este stabilită de server.
- Atașamentele private sunt accesate doar după verificarea drepturilor.

Perechea `(sender_id, client_message_id)` trebuie să fie unică.

Această regulă împiedică salvarea repetată a aceluiași mesaj atunci când utilizatorul reîncearcă trimiterea.

Modelul reprezintă structura propusă pentru proiectare.

## 4. API și reguli de acces

URL de bază propus: `/api/v1`

| Operație | Metodă și endpoint | Succes | Erori |
|---|---|---|---|
| Lista conversațiilor | GET /conversations | 200 | 401, 503 |
| Citirea mesajelor | GET /conversations/{userId}/messages | 200 | 400, 401, 403, 404, 503 |
| Trimiterea mesajului text | POST /messages | 201, 200 | 400, 401, 403, 404, 409, 429, 503 |
| Marcarea ca citit | PATCH /messages/{id}/read | 204 | 401, 403, 404, 503 |

Toate endpoint-urile sunt private și necesită o sesiune autentificată.

Identitatea utilizatorului este verificată de backend. Contractele API sunt propuse pentru această proiectare și nu reprezintă obligatoriu denumirile fișierelor PHP existente.

### 4.1. Trimiterea unui mesaj

Cerere:

```http
POST /api/v1/messages
Content-Type: application/json
```

```json
{
  "receiverId": 2,
  "content": "Bună! Ce mai faci?",
  "clientMessageId": "550e8400-e29b-41d4-a716-446655440000"
}
```

Răspuns 201 Created:

```json
{
  "id": 101,
  "senderId": 1,
  "receiverId": 2,
  "content": "Bună! Ce mai faci?",
  "clientMessageId": "550e8400-e29b-41d4-a716-446655440000",
  "createdAt": "2026-11-27T10:30:00Z",
  "readAt": null
}
```

Expeditorul și data salvării sunt stabilite de server.

### 4.2. Citirea mesajelor

Cerere:

`GET /api/v1/conversations/2/messages?limit=20`

Răspuns 200:

```json
{
  "items": [
    {
      "id": 101,
      "senderId": 1,
      "receiverId": 2,
      "content": "Bună! Ce mai faci?",
      "createdAt": "2026-11-27T10:30:00Z",
      "readAt": null
    }
  ],
  "nextCursor": null
}
```

Mesajele sunt ordonate descrescător după ID.

Limita implicită este de 20 de mesaje, iar limita maximă este de 50.

Pentru mesajele mai vechi, clientul trimite cursorul primit în răspuns. Dacă `nextCursor` este null, nu mai există mesaje de încărcat.

### 4.3. Exemplu de eroare

Răspuns 400 Bad Request:

```json
{
  "code": "empty_message",
  "message": "Mesajul nu poate fi gol"
}
```

Toate erorile folosesc aceeași structură: `code` și `message`.

## 5. Fluxul normal

Scenariu: utilizatorul A trimite un mesaj utilizatorului B.

```mermaid
sequenceDiagram
    actor A as Utilizator A
    participant F as Frontend React
    participant API as Backend PHP
    participant DB as MySQL
    actor B as Utilizator B

    A->>F: Scrie mesajul
    F->>F: Generează clientMessageId
    F->>API: POST /api/v1/messages
    API->>API: Verifică autentificarea și datele
    API->>DB: Salvează mesajul
    DB-->>API: Confirmă salvarea
    API-->>F: 201 și datele mesajului
    F-->>A: Afișează mesajul trimis

    B->>API: Cerere periodică pentru mesaje
    API->>API: Verifică dreptul de acces
    API->>DB: Citește conversația
    DB-->>API: Mesajele salvate
    API-->>B: Afișează mesajul nou
```

**Punctul de succes:** mesajul este salvat în MySQL, expeditorul primește confirmarea, iar destinatarul îl poate vedea la următoarea actualizare.

## 6. Erori și recuperare

| Situație | Comportament |
|---|---|
| Utilizator neautentificat | 401, solicită autentificarea |
| Mesaj gol sau prea lung | 400, nu salvează |
| Acces la mesajul altui utilizator | 403, refuză accesul |
| Destinatar inexistent | 404, nu salvează |
| Prea multe cereri | 429, clientul așteaptă conform Retry-After |
| MySQL indisponibil | 503, permite reîncercarea |
| Răspuns pierdut după salvare | Repetă cererea cu același clientMessageId |
| Același identificator, alt conținut | 409, refuză cererea |

### 6.1. Recuperarea după pierderea răspunsului

```mermaid
sequenceDiagram
    actor U as Utilizator
    participant F as Frontend
    participant API as Backend PHP
    participant DB as MySQL

    U->>F: Trimite mesajul
    F->>API: POST cu clientMessageId
    API->>DB: Salvează mesajul
    DB-->>API: Mesaj salvat
    API--xF: Răspuns pierdut

    F-->>U: Trimitere neconfirmată
    U->>F: Reîncearcă
    F->>API: POST cu același clientMessageId
    API->>DB: Verifică identificatorul
    DB-->>API: Mesajul există deja
    API-->>F: 200 și mesajul existent
    F-->>U: Mesaj trimis
```

Serverul verifică identificatorul unic înainte de salvare.

Dacă mesajul există deja și conținutul cererii este identic, serverul returnează mesajul existent cu statusul 200.

Dacă identificatorul este reutilizat pentru alt conținut sau alt destinatar, serverul returnează 409.

Cheia unică din MySQL împiedică duplicatele chiar și în cazul cererilor simultane.

Astfel, mesajul nu apare de două ori în conversație.

## 7. Soluții analizate

Pentru primirea mesajelor noi am analizat două soluții: Polling și WebSocket.

| Criteriu | Polling | WebSocket |
|---|---|---|
| Comunicare | Cereri HTTP periodice | Conexiune permanentă |
| Primirea mesajelor | La următoarea actualizare | Aproape instantaneu |
| Implementare | Mai simplă | Mai complexă |
| Cereri către server | Mai multe cereri HTTP | Mai puține cereri periodice |
| Compatibilitate | Potrivită pentru PHP API | Necesită suport pentru conexiuni persistente |
| Recuperare | Repetarea cererii | Reconectare și sincronizare |
| Cost inițial | Mai redus | Infrastructură suplimentară |

Ambele soluții folosesc autentificarea, salvarea mesajelor în MySQL și verificarea accesului.

**Decizie:** pentru etapa inițială aleg Polling, deoarece este mai simplu de integrat în arhitectura React și PHP.

Frontend-ul poate verifica mesajele noi la fiecare 5 secunde, cât timp conversația este deschisă.

**Dezavantaj:** mesajele pot apărea cu o mică întârziere, iar cererile periodice cresc încărcarea serverului.

Dacă 30 de utilizatori au conversațiile deschise:

30 / 5 = 6 cereri/secundă

Aceste cereri sunt incluse în estimarea generală de încărcare. Restul operațiilor sunt estimate la 4 cereri/secundă.

Dacă numărul utilizatorilor crește, soluția WebSocket poate fi analizată pentru o versiune ulterioară.

## 8. Comportamentul interfeței

| Stare | Comportament |
|---|---|
| Încărcare | Afișează indicatorul de încărcare |
| Conversație goală | Afișează un mesaj informativ |
| Trimitere | Mesajul este în așteptare |
| Succes | Afișează mesajul confirmat |
| Eroare | Afișează mesajul de eroare și opțiunea de reîncercare |
| Citit | Actualizează starea mesajului |

## 9. Verificări propuse

| Test | Rezultat așteptat |
|---|---|
| Trimiterea unui mesaj valid | 201, mesaj salvat |
| Trimiterea unui mesaj gol | 400, mesaj respins |
| Cerere fără autentificare | 401 |
| Citirea unui mesaj fără drepturi | 403 |
| Repetarea aceleiași trimiteri | 200, fără duplicat |
| Același identificator cu alt text | 409 |
| Conversație fără mesaje | 200, listă goală |
| Marcarea mesajului ca citit | 204, starea actualizată |
| Baza de date indisponibilă | 503, fără confirmare falsă |

Acestea sunt verificări propuse pentru implementare, nu teste executate în cadrul lucrului individual.

## Concluzie

Am proiectat funcționalitatea de mesagerie privată, stabilind componentele, modelul de date, endpoint-urile și regulile de acces.

Soluția aleasă permite comunicarea între utilizatori, protejarea conversațiilor și recuperarea în cazul întreruperii unei cereri.
