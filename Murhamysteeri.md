# Rikostapahtuma:

Murhamysteeri löytyy osoitteesta [https://mystery.knightlab.com/](https://mystery.knightlab.com/)

> Security footage shows that there were 2 witnesses. The first witness lives at the last house on `"Northwestern Dr"`. 
The second witness, named Annabel, lives somewhere on `"Franklin Ave"`.

## Kysely 

```sql 
        SELECT *
	FROM crime_scene_report
	WHERE city = 'SQL City' AND type = 'murder' AND date = 20180115;
```

# 1. Silminnäkijä
> Viimeinen talo Northwest Dr:lla on 4919

```sql
SELECT MAX(address_number)
FROM person
WHERE address_street_name = 'Northwestern Dr';
```

|id | name | license_id | address_number | address_street_name | ssn |
|---|---|---|---|---|---|
| 14887 | Morty Schapiro | 118009 | 4919 | Northwestern Dr | 111564949 |

```sql
SELECT *
FROM person
WHERE address_number = 4919 AND address_street_name = 'Northwestern Dr';
```

| person_id | transcript |
|---|---|
| 14887 | I heard a gunshot and then saw a man run out. He had a `"Get Fit Now Gym"` bag. The membership number on the bag started with `"48Z"`. Only gold members have those bags. The man got into a car with a plate that included `"H42W"`. |

```sql
SELECT *
FROM interview
WHERE person_id = 14887;
```

# 2. Silminnäkijä

| id | name | license_id | address_number | address_street_name | ssn |
|---|---|---|---|---|---|
| 16371 | Annabel Miller | 490173 | 103 | Franklin Ave | 318771143 |

```sql
SELECT *
FROM person
WHERE address_street_name = 'Franklin Ave' AND name LIKE 'Annabel%';
```

| person_id | transcript |
|---|---|
| 16371 | I saw the murder happen, and I recognized the killer from my gym when I was working out last week on `January the 9th.` |

```sql
SELECT *
FROM interview
WHERE person_id = 16371;
```

## GOLD Members:

| id | person_id | name | membership_start_date | membership_status |
|---|---|---|---|---|
| 48Z7A | 28819 | Joe Germuska | 20160305 | gold |
| 48Z55 | 67318 | Jeremy Bowers | 20160101 | gold |

```sql
SELECT *
FROM get_fit_now_member
WHERE membership_status = 'gold' AND id LIKE '48Z%'
```

## Rekisterikilven tulos:

| license | person |
|---|---|
| 423327 | 67318 |

> (Jeremy Bowers) 

```sql
SELECT drivers_license.id AS license, person.id AS person
FROM drivers_license INNER JOIN person ON drivers_license.id = person.license_id
WHERE plate_number LIKE '%H42W%' AND gender = 'male' AND person.id IN (28819, 67318);
```
