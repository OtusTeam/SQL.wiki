# Домашнее задание: Использование функций обработки и анализа данных в SQL

**Описание задачи:**

Вы продолжаете работать с базой данных онлайн-проката фильмов. Вам необходимо написать SQL-запросы, используя CTE, подзапросы, объединение данных (UNION), а также различные типы JOIN.

**Таблицы базы данных:**

1. **Movie**
   - `movie_id` (PK)
   - `title`
   - `release_year`
   - `genre`
   - `rating` (DECIMAL)
   - `duration` (INT, в минутах)
   - `description`

2. **Customer**
   - `customer_id` (PK)
   - `first_name`
   - `last_name`
   - `email`
   - `phone_number`
   - `address`
   - `registration_date` (DATE)

3. **Rental**
   - `rental_id` (PK)
   - `customer_id` (FK)
   - `movie_id` (FK)
   - `rental_date` (DATE)
   - `return_date` (DATE)

**Задания:**

1. Напишите запрос, который выводит список фильмов вместе с именами и фамилиями актеров, сыгравших в них. Отсортируйте результат по названию фильма и фамилии актера.
2. Напишите запрос, который выводит список всех клиентов и, если они совершали аренды, то укажите дату последней аренды. Если клиент не совершал аренды, дата аренды должна быть NULL.
3. Напишите запрос, который выводит название фильмов, чья продолжительность больше средней продолжительности всех фильмов в базе данных.
4. Используя CTE, напишите запрос, который вычисляет количество аренд для каждого жанра и выводит жанры с общим количеством аренд, отсортированных по количеству аренд в порядке убывания.
5. Напишите запрос, который выводит список всех уникальных имен актеров и клиентов в одном столбце. Укажите, что это за тип лица с помощью дополнительного столбца (например, "Актер" или "Клиент").


`
# SQL-код для создания базы данных и наполнения её тестовыми данными (PostgreSQL)

```sql
-- Создание таблицы Movie
CREATE TABLE Movie (
    movie_id SERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    release_year INT,
    genre VARCHAR(100),
    rating DECIMAL(2,1),
    duration INT,
    description TEXT
);

-- Создание таблицы Customer
CREATE TABLE Customer (
    customer_id SERIAL PRIMARY KEY,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    email VARCHAR(255),
    phone_number VARCHAR(20),
    address VARCHAR(255),
    registration_date DATE
);

-- Создание таблицы Rental
CREATE TABLE Rental (
    rental_id SERIAL PRIMARY KEY,
    customer_id INT REFERENCES Customer(customer_id),
    movie_id INT REFERENCES Movie(movie_id),
    rental_date DATE,
    return_date DATE
);

-- Наполнение таблицы Movie тестовыми данными
INSERT INTO Movie (title, release_year, genre, rating, duration, description) VALUES
('Inception', 2010, 'Sci-Fi', 8.8, 148, 'A thief who steals corporate secrets through the use of dream-sharing technology.'),
('The Dark Knight', 2008, 'Action', 9.0, 152, 'Batman battles the Joker in Gotham City.'),
('Interstellar', 2014, 'Sci-Fi', 8.6, 169, 'A team of explorers travel through a wormhole in space.'),
('The Matrix', 1999, 'Sci-Fi', 8.7, 136, 'A computer hacker learns about the true nature of reality.'),
('Forrest Gump', 1994, 'Drama', 8.8, 142, 'The presidencies of Kennedy and Johnson through the eyes of an Alabama man.'),
('Avatar', 2009, 'Sci-Fi', 7.8, 162, 'A paraplegic Marine dispatched to the moon Pandora on a unique mission.'),
('Titanic', 1997, 'Romance', 7.8, 195, 'A seventeen-year-old aristocrat falls in love with a kind but poor artist.'),
('The Godfather', 1972, 'Crime', 9.2, 175, 'An organized crime dynasty\'s aging patriarch transfers control to his son.'),
('Pulp Fiction', 1994, 'Crime', 8.9, 154, 'The lives of two mob hitmen, a boxer, and others intertwine in four tales.'),
('The Shawshank Redemption', 1994, 'Drama', 9.3, 142, 'Two imprisoned men bond over a number of years.'),
('The Lord of the Rings: The Return of the King', 2003, 'Fantasy', 8.9, 201, 'Gandalf and Aragorn lead the World of Men against Sauron\'s army.'),
('Star Wars: Episode V - The Empire Strikes Back', 1980, 'Sci-Fi', 8.7, 124, 'After the Rebels are overpowered by the Empire on the ice planet Hoth.'),
('Fight Club', 1999, 'Drama', 8.8, 139, 'An insomniac office worker and a soap maker form an underground club.'),
('The Silence of the Lambs', 1991, 'Thriller', 8.6, 118, 'A young F.B.I. cadet must confide in an incarcerated cannibal killer.'),
('Saving Private Ryan', 1998, 'War', 8.6, 169, 'Following the Normandy Landings, a group of U.S. soldiers go behind enemy lines.'),
('Schindler\'s List', 1993, 'Biography', 8.9, 195, 'In German-occupied Poland during World War II, Oskar Schindler becomes concerned.'),
('The Green Mile', 1999, 'Crime', 8.6, 189, 'The lives of guards on Death Row are affected by one of their charges.'),
('Gladiator', 2000, 'Action', 8.5, 155, 'A former Roman General sets out to exact vengeance against the corrupt emperor.'),
('Jurassic Park', 1993, 'Adventure', 8.1, 127, 'A pragmatic paleontologist visiting an almost complete theme park.'),
('Braveheart', 1995, 'Biography', 8.3, 178, 'Scottish warrior William Wallace leads his countrymen in a rebellion.'),
('Terminator 2: Judgment Day', 1991, 'Action', 8.5, 137, 'A cyborg, identical to the one who failed to kill Sarah Connor, must protect her son.'),
('The Lion King', 1994, 'Animation', 8.5, 88, 'Lion prince Simba and his father are targeted by his bitter uncle.'),
('Back to the Future', 1985, 'Adventure', 8.5, 116, 'Marty McFly, a 17-year-old high school student, is accidentally sent back in time.'),
('Die Hard', 1988, 'Action', 8.2, 132, 'An NYPD officer tries to save his wife and others taken hostage.'),
('Aliens', 1986, 'Sci-Fi', 8.3, 137, 'Ellen Ripley is rescued by a deep salvage team after being in hypersleep.'),
('Toy Story', 1995, 'Animation', 8.3, 81, 'A cowboy doll is profoundly threatened and jealous when a new spaceman figure supplants him.'),
('The Departed', 2006, 'Crime', 8.5, 151, 'An undercover cop and a mole in the police attempt to identify each other.'),
('The Prestige', 2006, 'Drama', 8.5, 130, 'After a tragic accident, two stage magicians engage in a battle to create the ultimate illusion.'),
('Memento', 2000, 'Mystery', 8.4, 113, 'A man with short-term memory loss attempts to track down his wife\'s murderer.'),
('Se7en', 1995, 'Crime', 8.6, 127, 'Two detectives hunt a serial killer who uses the seven deadly sins as his motives.'),
('Up', 2009, 'Animation', 8.2, 96, '78-year-old Carl Fredricksen travels to Paradise Falls in his house.');

-- Наполнение таблицы Customer тестовыми данными
INSERT INTO Customer (first_name, last_name, email, phone_number, address, registration_date) VALUES
('John', 'Doe', 'john.doe@example.com', '1234567890', '123 Main St', '2023-01-15'),
('Jane', 'Smith', 'jane.smith@example.com', '2345678901', '456 Elm St', '2023-02-20'),
('Michael', 'Johnson', 'michael.johnson@example.com', '3456789012', '789 Oak St', '2023-03-05'),
('Emily', 'Davis', 'emily.davis@example.com', '4567890123', '135 Pine St', '2023-04-12'),
('William', 'Brown', 'william.brown@example.com', '5678901234', '246 Maple St', '2023-05-25'),
('Olivia', 'Wilson', 'olivia.wilson@example.com', '6789012345', '357 Cedar St', '2023-06-30'),
('James', 'Taylor', 'james.taylor@example.com', '7890123456', '468 Spruce St', '2023-07-08'),
('Sophia', 'Anderson', 'sophia.anderson@example.com', '8901234567', '579 Birch St', '2023-08-15'),
('Benjamin', 'Thomas', 'benjamin.thomas@example.com', '9012345678', '680 Walnut St', '2023-09-22'),
('Isabella', 'Jackson', 'isabella.jackson@example.com', '0123456789', '791 Cherry St', '2023-10-01'),
('Daniel', 'White', 'daniel.white@example.com', '1023456789', '802 Ash St', '2023-11-11'),
('Mia', 'Harris', 'mia.harris@example.com', '1123456789', '913 Willow St', '2023-12-20'),
('Ethan', 'Martin', 'ethan.martin@example.com', '1223456789', '124 Poplar St', '2022-01-05'),
('Charlotte', 'Thompson', 'charlotte.thompson@example.com', '1323456789', '235 Fir St', '2022-02-14'),
('Alexander', 'Garcia', 'alexander.garcia@example.com', '1423456789', '346 Cypress St', '2022-03-23'),
('Amelia', 'Martinez', 'amelia.martinez@example.com', '1523456789', '457 Sycamore St', '2022-04-30'),
('Jacob', 'Robinson', 'jacob.robinson@example.com', '1623456789', '568 Palm St', '2022-05-07'),
('Harper', 'Clark', 'harper.clark@example.com', '1723456789', '679 Redwood St', '2022-06-16'),
('Michael', 'Rodriguez', 'michael.rodriguez@example.com', '1823456789', '780 Magnolia St', '2022-07-25'),
('Evelyn', 'Lewis', 'evelyn.lewis@example.com', '1923456789', '891 Dogwood St', '2022-08-02'),
('Daniel', 'Lee', 'daniel.lee@example.com', '2023456789', '902 Hickory St', '2022-09-09'),
('Sofia', 'Walker', 'sofia.walker@example.com', '2123456789', '103 Juniper St', '2022-10-18'),
('Matthew', 'Hall', 'matthew.hall@example.com', '2223456789', '214 Hemlock St', '2022-11-27'),
('Avery', 'Allen', 'avery.allen@example.com', '2323456789', '325 Cottonwood St', '2022-12-06'),
('Joseph', 'Young', 'joseph.young@example.com', '2423456789', '436 Beech St', '2021-01-13'),
('Ella', 'Hernandez', 'ella.hernandez@example.com', '2523456789', '547 Aspen St', '2021-02-22'),
('David', 'King', 'david.king@example.com', '2623456789', '658 Alder St', '2021-03-31'),
('Abigail', 'Wright', 'abigail.wright@example.com', '2723456789', '769 Cedar St', '2021-04-09'),
('Christopher', 'Lopez', 'christopher.lopez@example.com', '2823456789', '870 Sequoia St', '2021-05-18'),
('Avery', 'Hill', 'avery.hill@example.com', '2923456789', '981 Redwood St', '2021-06-27'),
('Andrew', 'Scott', 'andrew.scott@example.com', '3023456789', '192 Cedar St', '2021-07-06');

-- Наполнение таблицы Rental тестовыми данными
INSERT INTO Rental (customer_id, movie_id, rental_date, return_date) VALUES
(1, 5, '2023-01-20', '2023-01-25'),
(2, 10, '2023-02-22', '2023-02-28'),
(3, 15, '2023-03-10', '2023-03-15'),
(4, 20, '2023-04-18', '2023-04-23'),
(5, 25, '2023-05-27', '2023-06-02'),
(6, 2, '2023-06-05', '2023-06-10'),
(7, 7, '2023-07-12', '2023-07-17'),
(8, 12, '2023-08-20', '2023-08-25'),
(9, 17, '2023-09-28', '2023-10-03'),
(10, 22, '2023-10-06', '2023-10-11'),
(11, 27, '2023-11-14', '2023-11-19'),
(12, 3, '2023-12-22', '2023-12-27'),
(13, 8, '2022-01-08', '2022-01-13'),
(14, 13, '2022-02-16', '2022-02-21'),
(15, 18, '2022-03-24', '2022-03-29'),
(16, 23, '2022-04-01', '2022-04-06'),
(17, 28, '2022-05-09', '2022-05-14'),
(18, 4, '2022-06-17', '2022-06-22'),
(19, 9, '2022-07-25', '2022-07-30'),
(20, 14, '2022-08-02', '2022-08-07'),
(21, 19, '2022-09-10', '2022-09-15'),
(22, 24, '2022-10-18', '2022-10-23'),
(23, 29, '2022-11-26', '2022-12-01'),
(24, 1, '2022-12-04', '2022-12-09'),
(25, 6, '2021-01-12', '2021-01-17'),
(26, 11, '2021-02-20', '2021-02-25'),
(27, 16, '2021-03-28', '2021-04-02'),
(28, 21, '2021-04-05', '2021-04-10'),
(29, 26, '2021-05-13', '2021-05-18'),
(30, 30, '2021-06-21', '2021-06-26'),
(1, 2, '2021-07-29', '2021-08-03'),
(2, 4, '2021-08-06', '2021-08-11'),
(3, 6, '2021-09-14', '2021-09-19'),
(4, 8, '2021-10-22', '2021-10-27'),
(5, 10, '2021-11-30', '2021-12-05');
`