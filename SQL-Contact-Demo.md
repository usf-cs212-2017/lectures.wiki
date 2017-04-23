This example sets up several tables of USFCS professor contact information. 

## Setup Statements

### Setup Table of Professors

```sql
CREATE TABLE contact_names (
usfid CHAR(10)    NOT NULL PRIMARY KEY,
first VARCHAR(20) NOT NULL,
last  VARCHAR(20) NOT NULL
);
```

```sql
INSERT INTO contact_names
(usfid, first, last)
VALUES
('apjoshi',   'Alark',   'Joshi'  ),
('benson',    'Greg',    'Benson' ),
('byuksel',   'Beste',   'Yuksel' ),
('ejung2',    'EJ',      'Jung'   ),
('galles',    'David',   'Galles' ),
('peter',     'Peter',   'Pacheco'),
('okarpenko', 'Olga',    'Karpenko'),
('sjengle',   'Sophie',  'Engle'  ),
('snrollins', 'Sami',    'Rollins'),
('tjparr',    'Terence', 'Parr'   ),
('wolberd',   'David',   'Wolber' );
```

### Setup Table of Twitter Accounts

```sql
CREATE TABLE contact_twitter (
twitterid   CHAR(15) NOT NULL PRIMARY KEY,
usfid       CHAR(10) NOT NULL,
FOREIGN KEY (usfid)
REFERENCES  contact_names (usfid)
);
```

```sql
INSERT INTO contact_twitter
(usfid, twitterid)
VALUES
('benson',    'gregorydbenson'),
('byuksel',   'BesteFYuksel'),
('sjengle',   'sjengle'),
('apjoshi',   'alark'),
('tjparr',    'the_antlr_guy'),
('snrollins', 'samirollins'),
('wolberd',   'wolberd');
```

### Setup Table of Courses

```sql
CREATE TABLE contact_courses (
courseid INTEGER NOT NULL AUTO_INCREMENT PRIMARY KEY,
usfid    CHAR(10) NOT NULL,
course   CHAR(10) NOT NULL,
FOREIGN KEY (usfid)
REFERENCES  contact_names (usfid)
);
```

```sql
INSERT INTO contact_courses
(usfid, course)
VALUES
('ejung2',    'CS 480' ),
('galles',    'CS 420' ),
('galles',    'CS 414' ),
('galles',    'CS 411' ),
('sjengle',   'CS 360' ),
('tjparr',    'CS 345' ),
('ejung2',    'CS 333' ),
('benson',    'CS 326' ),
('peter',     'CS 315' ),
('galles',    'CS 245' ),
('okarpenko', 'CS 245' ),
('peter',     'CS 220' ),
('snrollins', 'CS 212' ),
('sjengle',   'CS 212' ),
('ejung2',    'CS 112' ),
('apjoshi',   'CS 112' ),
('okarpenko', 'CS 112' ),
('tjparr',    'CS 110' ),
('benson',    'CS 110' ),
('wolberd',   'CS 107' ),
('snrollins', 'CS 107' ),
('apjoshi',   'CS 107' ),
('byuksel',   'CS 107' );
```

## Select Statements

### Twitter Table

| name         | twitter         |
|:-------------|:----------------|
| Greg Benson  | @gregorydbenson |
| Sophie Engle | @sjengle        |
| Alark Joshi  | @alark          |
| Terence Parr | @the_antlr_guy  |
| Sami Rollins | @samirollins    |
| David Wolber | @wolberd        |
| Beste Yuksel | @BesteFYuksel   |


```sql
SELECT
CONCAT(first, ' ', last) AS 'name',
CONCAT('@', twitterid) AS 'twitter'
FROM contact_names
NATURAL JOIN contact_twitter
ORDER BY contact_names.last;
```

### Courses Table

| course | professors                                            |
|:-------|:------------------------------------------------------|
| CS 107 | Alark Joshi, Sami Rollins, David Wolber, Beste Yuksel |
| CS 110 | Greg Benson, Terence Parr                             |
| CS 112 | Alark Joshi, EJ Jung, Olga Karpenko                   |
| CS 212 | Sophie Engle, Sami Rollins                            |
| CS 220 | Peter Pacheco                                         |
| CS 245 | David Galles, Olga Karpenko                           |
| CS 315 | Peter Pacheco                                         |
| CS 326 | Greg Benson                                           |
| CS 333 | EJ Jung                                               |
| CS 345 | Terence Parr                                          |
| CS 360 | Sophie Engle                                          |
| CS 411 | David Galles                                          |
| CS 414 | David Galles                                          |
| CS 420 | David Galles                                          |
| CS 480 | EJ Jung                                               |

```sql
SELECT
course,
GROUP_CONCAT(
  CONCAT(first, ' ', last)
  ORDER BY last
  SEPARATOR ', ') AS 'professors'
FROM contact_courses
NATURAL LEFT OUTER JOIN contact_names
GROUP BY course
ORDER BY course, last;
```

### Names Table

| name          | email               | twitter         | courses                        |
|:--------------|:--------------------|:----------------|:-------------------------------|
| Greg Benson   | benson@usfca.edu    | @gregorydbenson | CS 110, CS 326                 |
| Sophie Engle  | sjengle@usfca.edu   | @sjengle        | CS 212, CS 360                 |
| David Galles  | galles@usfca.edu    |                 | CS 245, CS 411, CS 414, CS 420 |
| Alark Joshi   | apjoshi@usfca.edu   | @alark          | CS 107, CS 112                 |
| EJ Jung       | ejung2@usfca.edu    |                 | CS 112, CS 333, CS 480         |
| Olga Karpenko | okarpenko@usfca.edu |                 | CS 112, CS 245                 |
| Peter Pacheco | peter@usfca.edu     |                 | CS 220, CS 315                 |
| Terence Parr  | tjparr@usfca.edu    | @the_antlr_guy  | CS 110, CS 345                 |
| Sami Rollins  | snrollins@usfca.edu | @samirollins    | CS 107, CS 212                 |
| David Wolber  | wolberd@usfca.edu   | @wolberd        | CS 107                         |
| Beste Yuksel  | byuksel@usfca.edu   | @BesteFYuksel   | CS 107                         |

```sql
SELECT
CONCAT(first, ' ', last) AS 'name',
CONCAT(usfid, '@usfca.edu') AS 'email',
IFNULL(CONCAT('@', twitterid), '') AS 'twitter',
GROUP_CONCAT(course ORDER BY course SEPARATOR ', ') AS 'courses'
FROM contact_names
NATURAL LEFT OUTER JOIN contact_twitter
NATURAL LEFT OUTER JOIN contact_courses
GROUP BY contact_names.usfid
ORDER BY contact_names.last;
```