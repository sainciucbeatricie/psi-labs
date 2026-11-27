# High-Level Design – VibeSpace

## 1. Problema și scopul sistemului

VibeSpace este o rețea socială care oferă utilizatorilor posibilitatea de a comunica, de a publica informații și de a interacționa într-un singur loc.

| Element | Descriere |
|---|---|
| Problema | Necesitatea unei platforme pentru comunicare și distribuirea conținutului |
| Utilizator neautentificat | Se poate înregistra, autentifica și recupera parola |
| Utilizator autentificat | Publică, urmărește persoane și comunică prin mesaje |
| Serviciu extern | Gmail SMTP pentru trimiterea e-mailurilor |
| Obiectiv | Comunicare simplă, rapidă și sigură |
| Nu include | Apeluri video, transmisiuni live și plăți online |
| Constrângeri | Securitatea datelor, dimensiunea fișierelor și disponibilitatea sistemului |

## 2. Cerințe funcționale

| Prioritate | Cerință |
|---|---|
| MUST | Înregistrarea și autentificarea utilizatorilor |
| MUST | Recuperarea parolei prin e-mail |
| MUST | Vizualizarea și modificarea profilului personal |
| MUST | Crearea postărilor cu text și fotografii |
| MUST | Aprecierea și comentarea postărilor |
| MUST | Urmărirea altor utilizatori |
| MUST | Trimiterea și primirea mesajelor private |
| MUST | Protejarea conversațiilor private |
| SHOULD | Notificări pentru interacțiunile utilizatorilor |
| SHOULD | Interfață adaptată pentru telefon și calculator |
| SHOULD | Mesaje clare în cazul erorilor |
| MUST NOT | Accesul neautorizat la datele private |
| MUST NOT | Stocarea parolelor în format text simplu |

## 3. Calitate și încărcare

### 3.1. Cerințe de calitate

| Măsură | Țintă | Condiție |
|---|---|---|
| Timp de răspuns p95 | Maximum 2 secunde | Cereri obișnuite, fără încărcarea fișierelor mari |
| Confirmarea unui mesaj text p95 | Maximum 1 secundă | Conexiune stabilă și încărcare normală |
| Disponibilitate | Minimum 99,5% lunar | Sistem în producție |
| Securitate | Acces doar pentru utilizatorii autorizați | La fiecare cerere privată |
| Integritatea datelor | Fără mesaje duplicate la repetarea aceleiași cereri | Cereri cu același identificator |
| Fotografii într-un mesaj | Maximum 5 | La o singură trimitere |

### 3.2. Estimarea încărcării

| Indicator | Valoare estimată |
|---|---|
| Utilizatori înregistrați | 1.000 |
| Utilizatori activi simultan | 100 |
| Cereri pe utilizator | 6 pe minut |
| Încărcare estimată | 10 cereri/secundă |
| Rezervă de capacitate | 20% |
| Capacitate necesară | Minimum 12 cereri/secundă |

Calcul:

100 × 6 / 60 = 10 cereri/secundă

10 × 1,2 = 12 cereri/secundă

Valorile reprezintă estimări pentru proiectare, nu rezultate ale unor teste de performanță.

Încărcarea include cererile obișnuite și actualizarea periodică a mesajelor și notificărilor. Transferul fotografiilor și al fișierelor audio trebuie evaluat separat.

## 4. Arhitectura sistemului

### 4.1. System View

```mermaid
flowchart LR
    V["Vizitator"] -->|"Înregistrare și autentificare"| S["VibeSpace"]
    U["Utilizator autentificat"] -->|"Postări, profil și mesaje"| S
    S -->|"Trimitere e-mail"| G["Gmail SMTP"]
```

### 4.2. Container View

```mermaid
flowchart TB
    U["Utilizator"]

    subgraph S["Sistemul VibeSpace"]
        F["Frontend React"]
        B["Backend PHP API"]
        DB[("Baza de date MySQL")]
        FS[("Stocare fotografii și fișiere audio")]
        M["Modul e-mail PHPMailer"]

        F -->|"HTTP / JSON"| B
        B -->|"Citire și scriere"| DB
        B -->|"Salvare și citire fișiere"| FS
        B --> M
    end

    U -->|"HTTPS"| F
    M -->|"SMTP securizat"| G["Gmail SMTP"]
```

### 4.3. Responsabilitățile componentelor

| Componentă | Responsabilitate |
|---|---|
| Frontend React | Afișează interfața și trimite cereri |
| Backend PHP API | Validează cererile și execută logica aplicației |
| MySQL | Păstrează datele utilizatorilor și interacțiunile |
| Stocare fișiere | Păstrează fotografiile și mesajele vocale |
| PHPMailer | Pregătește și trimite e-mailurile |
| Gmail SMTP | Serviciu extern pentru livrarea e-mailurilor |

Frontend-ul nu accesează direct baza de date. Toate operațiile sunt efectuate prin backend.

În producție, comunicarea dintre browser și API se face prin HTTPS.

### 4.4. Modelul logic de date

| Entitate | Date principale |
|---|---|
| User | ID, nume, username, e-mail, parolă hash |
| Post | ID, autor, conținut, data publicării |
| PostMedia | ID, postare, referință către fișier |
| Comment | ID, postare, autor, text, dată |
| Like | Utilizator, postare |
| Follow | Utilizator care urmărește, utilizator urmărit |
| Message | ID, expeditor, destinatar, text, dată |
| MessageAttachment | ID, mesaj, tip, referință către fișier |
| MessageReaction | Mesaj, utilizator, reacție |
| Notification | ID, destinatar, tip, stare |
| PasswordReset | Utilizator, hash token, expirare |

Denumirile reprezintă modelul logic propus pentru sistem.

MySQL reprezintă sursa principală pentru datele utilizatorilor, postări, mesaje și notificări.

Fișierele media sunt păstrate separat, iar baza de date conține referințele către acestea.

Datele afișate temporar în frontend nu reprezintă sursa principală a informațiilor.

## 5. Fluxul principal și erori

Scenariu: utilizatorul se autentifică și trimite un mesaj privat.

```mermaid
sequenceDiagram
    actor U as Utilizator
    participant F as Frontend React
    participant B as Backend PHP
    participant DB as MySQL

    U->>F: Introduce datele de autentificare
    F->>B: Cerere de autentificare
    B->>DB: Verifică utilizatorul

    alt Date corecte
        DB-->>B: Datele utilizatorului
        B-->>F: Autentificare reușită
        F-->>U: Afișează pagina principală

        U->>F: Scrie și trimite mesajul
        F->>B: Cerere de trimitere
        B->>B: Verifică autentificarea
        B->>DB: Salvează mesajul

        alt Salvare reușită
            DB-->>B: Confirmare
            B-->>F: 201 Created
            F-->>U: Mesaj trimis
        else Baza de date indisponibilă
            DB-->>B: Eroare
            B-->>F: 503 Service Unavailable
            F-->>U: Mesajul nu a fost confirmat
        end
    else Date incorecte
        B-->>F: 401 Unauthorized
        F-->>U: Date de autentificare incorecte
    end
```

**Punctul de succes:** mesajul este salvat în baza de date și utilizatorul primește confirmarea.

### Tratarea erorilor

| Situație | Comportamentul sistemului |
|---|---|
| Date de autentificare greșite | Afișează un mesaj de eroare |
| MySQL indisponibil | Nu confirmă operația și permite reîncercarea |
| Gmail SMTP indisponibil | Informează utilizatorul că e-mailul nu a putut fi trimis |
| Fișier prea mare | Refuză încărcarea |
| Conexiune întreruptă | Păstrează temporar conținutul introdus și permite reîncercarea |

## 6. Soluții analizate

| Criteriu | Arhitectură monolitică modulară | Arhitectură cu microservicii |
|---|---|---|
| Organizare | Un backend cu module separate | Servicii independente |
| Implementare | Mai simplă | Mai complexă |
| Comunicare | Apeluri între module | Cereri între servicii |
| Scalare | Se scalează backend-ul | Se scalează fiecare serviciu |
| Integritatea datelor | Tranzacții mai simple | Necesită coordonare între servicii |
| Administrare | Mai ușoară | Necesită infrastructură suplimentară |
| Cost | Mai redus | Mai ridicat |
| Încărcare estimată | Potrivită pentru etapa inițială | Potrivită pentru un sistem mai mare |

**Decizie:** am ales arhitectura monolitică modulară, deoarece VibeSpace are un backend PHP comun și o bază de date MySQL.

Această soluție este mai simplă de dezvoltat și administrat pentru numărul estimat de utilizatori.

**Dezavantaj:** o problemă la backend poate afecta mai multe funcționalități ale aplicației.

Capacitatea și disponibilitatea trebuie verificate prin teste înainte de lansare.

## 7. Riscuri și întrebări deschise

| Risc / întrebare | Responsabil | Acțiune | Termen |
|---|---|---|---|
| Acces neautorizat | Dezvoltator backend | Verificarea identității și a drepturilor | Înainte de lansare |
| Pierderea datelor | Administrator BD | Backup și testarea restaurării | Înainte de lansare |
| Mesaje duplicate | Dezvoltator backend | Identificator unic pentru fiecare trimitere | Înainte de implementarea mecanismului |
| Fișiere nepermise | Dezvoltator backend | Validarea tipului și dimensiunii | Înainte de lansare |
| Gmail SMTP indisponibil | Dezvoltator backend | Tratarea erorilor de trimitere | Înainte de lansare |
| Creșterea numărului de utilizatori | Administrator sistem | Teste de încărcare | Înainte de extindere |
| Limita fișierelor audio | Dezvoltator backend | Stabilirea dimensiunii și duratei maxime | Înainte de lansare |
| Capacitatea de stocare media | Administrator sistem | Estimarea volumului și a costurilor | Înainte de lansare |

## 8. Legătura cu proiectarea detaliată

Funcționalitatea de mesagerie privată este descrisă în documentul:

[Medium-Level Design – Mesageria privată](MESSAGING-DESIGN.md)

## Concluzie

Am stabilit arhitectura generală a rețelei sociale VibeSpace, cerințele funcționale, componentele și principalele riscuri.

Soluția aleasă permite dezvoltarea și extinderea aplicației fără o infrastructură complicată în etapa inițială.
