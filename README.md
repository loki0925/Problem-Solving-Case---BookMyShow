# 🎬 BookMyShow Theatre Show Management

## 📌 Problem Statement

We need to design a relational database for a movie ticket booking platform (similar to BookMyShow). The system should:

* Display theatres
* List movies and their attributes
* Schedule shows for movies in different theatres/screens
* Allow querying shows for a given date and theatre

The schema should be normalized up to **BCNF**.

---

## 🏗️ Entities & Attributes

### 1. **Theatre**

* `theatre_id` (PK)
* `name`
* `location`

### 2. **Movie**

* `movie_id` (PK)
* `title`
* `language`
* `format` (2D, 3D, IMAX)
* `censor_rating` (U, UA, A)
* `duration` (minutes)

### 3. **Screen**

* `screen_id` (PK)
* `theatre_id` (FK → Theatre)
* `screen_number`
* `capacity`

### 4. **Show**

* `show_id` (PK)
* `movie_id` (FK → Movie)
* `theatre_id` (FK → Theatre)
* `screen_id` (FK → Screen)
* `show_date`
* `show_time`

---

## 🗄️ SQL Table Definitions

```sql
-- THEATRE TABLE
CREATE TABLE Theatre (
    theatre_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    location VARCHAR(100) NOT NULL
);

-- MOVIE TABLE
CREATE TABLE Movie (
    movie_id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(150) NOT NULL,
    language VARCHAR(50) NOT NULL,
    format VARCHAR(20) NOT NULL,
    censor_rating VARCHAR(10) NOT NULL,
    duration INT NOT NULL
);

-- SCREEN TABLE
CREATE TABLE Screen (
    screen_id INT AUTO_INCREMENT PRIMARY KEY,
    theatre_id INT NOT NULL,
    screen_number INT NOT NULL,
    capacity INT NOT NULL,
    FOREIGN KEY (theatre_id) REFERENCES Theatre(theatre_id)
);

-- SHOW TABLE
CREATE TABLE Show (
    show_id INT AUTO_INCREMENT PRIMARY KEY,
    movie_id INT NOT NULL,
    theatre_id INT NOT NULL,
    screen_id INT NOT NULL,
    show_date DATE NOT NULL,
    show_time TIME NOT NULL,
    FOREIGN KEY (movie_id) REFERENCES Movie(movie_id),
    FOREIGN KEY (theatre_id) REFERENCES Theatre(theatre_id),
    FOREIGN KEY (screen_id) REFERENCES Screen(screen_id)
);
```

---

## 📊 Sample Data

```sql
-- Insert Theatres
INSERT INTO Theatre (name, location)
VALUES
('PVR Nexus', 'Forum Mall, Bangalore'),
('INOX Central', 'Hyderabad');

-- Insert Movies
INSERT INTO Movie (title, language, format, censor_rating, duration)
VALUES
('Dasara', 'Telugu', '2D', 'UA', 156),
('Kisi Ka Bhai Kisi Ki Jaan', 'Hindi', '2D', 'UA', 145),
('Tu Jhoothi Main Makkar', 'Hindi', '2D', 'UA', 142),
('Avatar: The Way of Water', 'English', '3D', 'UA', 192);

-- Insert Screens
INSERT INTO Screen (theatre_id, screen_number, capacity)
VALUES
(1, 1, 200),
(1, 2, 250),
(2, 1, 180);

-- Insert Shows
INSERT INTO Show (movie_id, theatre_id, screen_id, show_date, show_time)
VALUES
(1, 1, 1, '2023-04-25', '12:15:00'),
(2, 1, 1, '2023-04-25', '13:00:00'),
(2, 1, 2, '2023-04-25', '16:10:00'),
(3, 1, 1, '2023-04-25', '13:15:00'),
(4, 1, 2, '2023-04-25', '19:20:00');
```

---

## 🔍 Queries

### P1 – Create Tables & Insert Data

(Provided above)

### P2 – List all shows for a given date at a given theatre

```sql
SELECT
    m.title AS movie_title,
    m.language,
    m.format,
    s.show_date,
    s.show_time,
    sc.screen_number
FROM Show s
JOIN Movie m ON s.movie_id = m.movie_id
JOIN Screen sc ON s.screen_id = sc.screen_id
JOIN Theatre t ON s.theatre_id = t.theatre_id
WHERE s.show_date = '2023-04-25'
  AND t.name = 'PVR Nexus';
```

### ✅ Example Output

```
movie_title                  | language | format | show_date  | show_time | screen_number
---------------------------------------------------------------------------------------
Dasara                       | Telugu   | 2D     | 2023-04-25 | 12:15:00  | 1
Kisi Ka Bhai Kisi Ki Jaan    | Hindi    | 2D     | 2023-04-25 | 13:00:00  | 1
Kisi Ka Bhai Kisi Ki Jaan    | Hindi    | 2D     | 2023-04-25 | 16:10:00  | 2
Tu Jhoothi Main Makkar       | Hindi    | 2D     | 2023-04-25 | 13:15:00  | 1
Avatar: The Way of Water     | English  | 3D     | 2023-04-25 | 19:20:00  | 2
```

---


* Schema follows **1NF, 2NF, 3NF, and BCNF**.
