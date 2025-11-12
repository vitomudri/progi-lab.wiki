# 4. Arhitektura sustava

## Opis arhitekture

## Obrazloženje odabira arhitekture

## Organizacija sustava na visokoj razini

## Organizacija aplikacije

---

# Baza podataka

## Opis tablica

### Users

| Atribut | Tip podatka | Opis varijable |
|----------|--------------|----------------|
| user_id | VARCHAR | Identifikator korisnika, PK |
| first_name | VARCHAR | Ime korisnika |
| last_name | VARCHAR | Prezime korisnika |
| email | VARCHAR | Email adresa (jedinstvena vrijednost) |
| password_hash | VARCHAR | Hashirana lozinka korisnika |
| registration_date | DATE | Datum registracije korisnika |
| status | VARCHAR | Status korisnika (‘aktivan’, ‘blokiran’, ‘nepotvrđen’) |
| role | VARCHAR | Uloga korisnika (‘instruktor’, ‘admin’, ‘polaznik’) |
| audit_log_enabled | BOOLEAN | Oznaka ima li korisnik uključeno bilježenje aktivnosti |
| must_change_password | BOOLEAN | Oznaka mora li korisnik promijeniti lozinku |

---

### Instructors

| Atribut | Tip podatka | Opis varijable |
|----------|--------------|----------------|
| instructor_id | VARCHAR | Identifikator instruktora, PK / FK prema Users(user_id) |
| biography | TEXT | Kratka biografija instruktora |
| specialization | VARCHAR | Specijalizacija instruktora |
| rating | NUMERIC(3,2) | Prosječna ocjena instruktora (0–5) |
| verified | BOOLEAN | Oznaka je li instruktor verificiran |

---

### Admins

| Atribut | Tip podatka | Opis varijable |
|----------|--------------|----------------|
| admin_id | VARCHAR | Identifikator administratora, PK / FK prema Users(user_id) |
| access_level | VARCHAR | Razina pristupa administratora |

---

### Students

| Atribut | Tip podatka | Opis varijable |
|----------|--------------|----------------|
| student_id | VARCHAR | Identifikator studenta, PK / FK prema Users(user_id) |
| skill_level | VARCHAR | Razina kulinarskog znanja |
| dietary_preferences | VARCHAR | Prehrambene preferencije studenta |
| favorite_cuisines | VARCHAR | Omiljene kuhinje |
| allergens | TEXT | Popis alergena ako ih ima |

---


### Courses

| Atribut | Tip podatka | Opis varijable |
|----------|--------------|----------------|
| course_id | SERIAL | Identifikator tečaja, PK |
| title | VARCHAR | Naziv tečaja |
| description | VARCHAR | Opis tečaja |
| difficulty | SMALLINT | Težina tečaja (1–5) |
| instructor_id | VARCHAR | Instruktor koji vodi tečaj, FK prema Users(user_id) |
| rating | NUMERIC(3,2) | Prosječna ocjena tečaja (0–5) |
| published_at | TIMESTAMP | Datum i vrijeme objave tečaja |

---

### Modules

| Atribut | Tip podatka | Opis varijable |
|----------|--------------|----------------|
| module_id | SERIAL | Identifikator modula, PK |
| title | VARCHAR | Naziv modula |
| description | VARCHAR | Opis modula |
| course_id | INTEGER | Tečaj kojem modul pripada, FK prema Courses(course_id) |

---

### Lessons

| Atribut | Tip podatka | Opis varijable |
|----------|--------------|----------------|
| lesson_id | SERIAL | Identifikator lekcije, PK |
| title | VARCHAR | Naziv lekcije |
| description | VARCHAR | Opis lekcije |
| video_url | VARCHAR | URL video materijala |
| duration | INTEGER | Trajanje lekcije u minutama |
| difficulty | SMALLINT | Težina lekcije (1–5) |
| module_id | INTEGER | Modul kojem lekcija pripada, FK prema Modules(module_id) |

---

### Recipes

| Atribut | Tip podatka | Opis varijable |
|----------|--------------|----------------|
| recipe_id | SERIAL | Identifikator recepta, PK |
| name | VARCHAR | Naziv recepta |
| description | VARCHAR | Opis recepta |
| prep_time | INTEGER | Vrijeme pripreme u minutama |
| number_of_servings | INTEGER | Broj porcija |
| lesson_id | INTEGER | Lekcija s kojom je recept povezan, FK prema Lessons(lesson_id) |

---

### LiveWorkshops

| Atribut | Tip podatka | Opis varijable |
|----------|--------------|----------------|
| workshop_id | SERIAL | Identifikator radionice, PK |
| title | VARCHAR | Naziv radionice |
| description | TEXT | Opis radionice |
| date_time | TIMESTAMP | Datum i vrijeme održavanja |
| seat_number | INTEGER | Broj dostupnih mjesta |
| duration | INTEGER | Trajanje u minutama |
| recording_url | TEXT | URL snimke radionice |
| instructor_id | VARCHAR | Instruktor koji vodi radionicu, FK prema Users(user_id) |

---

### Reservations

| Atribut | Tip podatka | Opis varijable |
|----------|--------------|----------------|
| reservation_id | SERIAL | Identifikator rezervacije, PK |
| user_id | VARCHAR | Korisnik koji je rezervirao, FK prema Users(user_id) |
| workshop_id | INTEGER | Radionica koja je rezervirana, FK prema LiveWorkshops(workshop_id) |
| status | VARCHAR | Status rezervacije (‘potvrđeno’, ‘otkazano’) |

---

### RatingsReviews

| Atribut | Tip podatka | Opis varijable |
|----------|--------------|----------------|
| review_id | SERIAL | Identifikator recenzije, PK |
| user_id | VARCHAR | Korisnik koji ostavlja recenziju, FK prema Users(user_id) |
| object_type | VARCHAR | Vrsta objekta (‘lekcija’, ‘tečaj’, ‘instruktor’) |
| object_id | INTEGER | ID objekta koji se ocjenjuje |
| rating | SMALLINT | Ocjena (1–5) |
| comment | TEXT | Komentar korisnika |
| date | DATE | Datum ostavljene recenzije |

---

### Certificates

| Atribut | Tip podatka | Opis varijable |
|----------|--------------|----------------|
| certificate_id | SERIAL | Identifikator certifikata, PK |
| student_id | VARCHAR | Student koji je dobio certifikat, FK prema Users(user_id) |
| course_id | INTEGER | Tečaj na koji se certifikat odnosi, FK prema Courses(course_id) |
| issued_date | DATE | Datum izdavanja certifikata |
| pdf_url | TEXT | URL datoteke certifikata |

---

### Notifications

| Atribut | Tip podatka | Opis varijable |
|----------|--------------|----------------|
| notification_id | SERIAL | Identifikator obavijesti, PK |
| user_id | VARCHAR | Korisnik kojem je obavijest poslana, FK prema Users(user_id) |
| content | TEXT | Sadržaj obavijesti |
| type | VARCHAR | Vrsta obavijesti (‘podsjetnik’, ‘novost’, ‘potvrda’) |
| status | VARCHAR | Status obavijesti (‘poslano’, ‘procitano’) |

---

### AuditLogs

| Atribut | Tip podatka | Opis varijable |
|----------|--------------|----------------|
| log_id | SERIAL | Identifikator zapisa, PK |
| user_id | VARCHAR | Korisnik koji je generirao akciju, FK prema Users(user_id) |
| action | TEXT | Opis radnje |
| date_time | TIMESTAMP | Datum i vrijeme događaja |

---

### Tabs

| Atribut | Tip podatka | Opis varijable |
|----------|--------------|----------------|
| tab_id | SERIAL | Identifikator taba, PK |
| name | VARCHAR | Naziv taba |

---

### RecipesTabs

| Atribut | Tip podatka | Opis varijable |
|----------|--------------|----------------|
| student_id | VARCHAR | Identifikator studenta, PK/FK prema Users(user_id) |
| tab_id | INTEGER | Identifikator taba, PK/FK prema Tabs(tab_id) |



 
## Dijagram baze podataka

---

# Dijagram razreda

---

# Dinamičko ponašanje aplikacije

## UML dijagram stanja

## UML dijagram aktivnosti
