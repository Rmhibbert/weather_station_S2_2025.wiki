# Setting up env file
Make sure you create a .env file in the root of the fullstack folder of the project 

<img width="270" height="834" alt="image" src="https://github.com/user-attachments/assets/95a505e2-3014-4b36-a864-38ff6c1f5dd7" />

Add this to your .env file
```
DATABASE_URL=postgres://postgres:password@localhost:5432/local_db
NEXT_PUBLIC_API_BASE_URL=http://localhost:3000/
```
.env files do not get commit to git so to make you life easier you can create a .env.example file in the same place with that code and it'll get committed.

# Connecting to docker
1. Docker needs to be running in the background for it to work so always make sure you have that open
2. In your **git bash terminal** on you vscode cd into fullstack folder using `cd fullstack/`
3. Now run `docker --version` this will make sure that docker is installed 
4. Now run `docker pull postgres` this downloads the latest PostgreSQL image
5. Now move to your **open** docker window, head on over to its built in terminal 

<img width="1251" height="719" alt="image" src="https://github.com/user-attachments/assets/e5fcc81d-0020-4a17-98d3-3ce466cc71a5" />

and run `docker run --name local_postgres -e POSTGRES_PASSWORD=password -d -p 5432:5432 postgres` to start PostgreSQL container

6. While still in the **docker terminal** you can run `docker ps` to check if the container is running
7. Now back to the **git bash** terminal in vs code run `docker exec -it local_postgres psql -U postgres` This opens the PostgreSQL interactive shell

8. You will be thrown into a shell session for postgres. 
9. Now that you in then shell you need to create your local database. Press enter a couple of times in the PostgreSQL interactive shell and run `CREATE DATABASE local_db;`
10. To enter your local data base run `\c local_db`

Now you are connected to docker

# Schema
Now that you are in your local db via the shell you can past the following scheme in.

```
CREATE TABLE devices (
    device_id varchar(30) PRIMARY KEY,
    device_name VARCHAR(255) NOT NULL
);

CREATE TABLE temperature (
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    device_id varchar(30) REFERENCES devices(device_id),
    temperature DECIMAL(7, 2),
    PRIMARY KEY (device_id, timestamp),
    UNIQUE (device_id, timestamp)
);

CREATE TABLE pressure (
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    device_id varchar(30) REFERENCES devices(device_id),
    pressure DECIMAL(7, 2),
    PRIMARY KEY (device_id, timestamp),
    UNIQUE (device_id, timestamp)
);

CREATE TABLE humidity (
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    device_id varchar(30) REFERENCES devices(device_id),
    humidity DECIMAL(7, 2),
    PRIMARY KEY (device_id, timestamp),
    UNIQUE (device_id, timestamp)
);

CREATE TABLE wind (
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    device_id varchar(30) REFERENCES devices(device_id),
    wind_speed DECIMAL(6, 3),
    wind_direction varchar(3),
    PRIMARY KEY (device_id, timestamp),
    UNIQUE (device_id, timestamp)
);

CREATE TABLE rain_gauge (
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    device_id varchar(30) REFERENCES devices(device_id),
    rain_gauge DECIMAL(5, 2),
    PRIMARY KEY (device_id, timestamp)
);

CREATE TABLE dust (
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    device_id varchar(30) REFERENCES devices(device_id),
    dust DECIMAL(5, 2),
    PRIMARY KEY (device_id, timestamp),
    UNIQUE (device_id, timestamp)
);

CREATE TABLE cloud_images (
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP PRIMARY KEY,
    image_data BYTEA
);

CREATE TABLE ai_result (
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP PRIMARY KEY,
    api_response JSONB NOT NULL
);

CREATE TABLE co2 (
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    device_id varchar(30) REFERENCES devices(device_id),
    co2_level DECIMAL(7, 2),
    PRIMARY KEY (device_id, timestamp),
    UNIQUE (device_id, timestamp)
);

CREATE TABLE gas (
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    device_id varchar(30) REFERENCES devices(device_id),
    gas_level DECIMAL(7, 2),
    PRIMARY KEY (device_id, timestamp),
    UNIQUE (device_id, timestamp)
);

CREATE TABLE rainfall_measurement (
    timestamp TIMESTAMP,
    device_id VARCHAR(30),
    rainfall_mm DECIMAL(5, 4)
);
```

# Adding data 

**Tables**
```
insert into devices (device_id, device_name) values
  ('temp-humidity', 'temp humidity'),       -- shared for temperature + humidity
  ('pressure',      'pressure sensor'),
  ('wind',          'wind sensor'),
  ('rain-gauge',    'rain gauge'),
  ('dust',          'dust sensor'),
  ('co2',           'co2 sensor'),
  ('gas',           'gas sensor')
on conflict (device_id) do nothing;
```
**Config**

```
\set days 7
\set per_day 5
```

**Temperature **

```
insert into temperature (device_id, timestamp, temperature)
select 'temp-humidity',
       (current_date - (i || ' day')::interval) + (j * interval '4 hours'),
       round((random() * 10 + 15)::numeric, 2)
from generate_series(0, :days-1) i
cross join generate_series(1, :per_day) j;
```

**Humidity**

```
insert into humidity (device_id, "timestamp", humidity)
select 
    'temp-humidity',
    (current_date - (i || ' day')::interval) + (j * interval '4 hours'),
    round((random() * 40 + 40)::numeric, 2)   -- 40–80 %RH
from generate_series(0, 6) i
cross join generate_series(1, 5) j;
```

**Pressure**

```
insert into pressure (device_id, "timestamp", pressure)
select 
    'pressure',
    (current_date - (i || ' day')::interval) + (j * interval '4 hours'),
    round((random() * 20 + 1005)::numeric, 2) -- 1005–1025 hPa
from generate_series(0, 6) i
cross join generate_series(1, 5) j;
```

**Wind**

```
insert into wind (device_id, "timestamp", wind_speed, wind_direction)
select 
    'wind',
    (current_date - (i || ' day')::interval) + (j * interval '4 hours'),
    round((random() * 8 + 0.5)::numeric, 3),  -- 0.5–8.5 m/s
    (array['N','NE','E','SE','S','SW','W','NW'])[ (floor(random()*8)+1)::int ]
from generate_series(0, 6) i
cross join generate_series(1, 5) j;
```

**Rain Gauge**

```
insert into rain_gauge (device_id, "timestamp", rain_gauge)
select 
    'rain-gauge',
    (current_date - (i || ' day')::interval) + (j * interval '4 hours'),
    round((random() * 3)::numeric, 2)         -- 0–3 mm
from generate_series(0, 6) i
cross join generate_series(1, 5) j;
```

**Dust**

```
insert into dust (device_id, "timestamp", dust)
select 
    'dust',
    (current_date - (i || ' day')::interval) + (j * interval '4 hours'),
    round((random() * 120 + 10)::numeric, 2)  -- 10–130 µg/m³
from generate_series(0, 6) i
cross join generate_series(1, 5) j;
```

**CO₂**

```
insert into co2 (device_id, "timestamp", co2_level)
select 
    'co2',
    (current_date - (i || ' day')::interval) + (j * interval '4 hours'),
    round((random() * 800 + 400)::numeric, 2) -- 400–1200 ppm
from generate_series(0, 6) i
cross join generate_series(1, 5) j;
```

**Gas**

```
insert into gas (device_id, "timestamp", gas_level)
select 
    'gas',
    (current_date - (i || ' day')::interval) + (j * interval '4 hours'),
    round((random() * 300 + 50)::numeric, 2)  -- 50–350 ppm
from generate_series(0, 6) i
cross join generate_series(1, 5) j;
```

**Rainfall Measurement**

```
insert into rainfall_measurement (device_id, "timestamp", rainfall_mm)
select 
    'rain-gauge',
    (current_date - (i || ' day')::interval) + (j * interval '4 hours'),
    round((random() * 0.8)::numeric, 4)       -- 0.0000–0.8000 mm
from generate_series(0, 6) i
cross join generate_series(1, 5) j;
```

# Explaining data code

### (current_date - (i || ' day')::interval) + (j * interval '4 hours'),

This is the second column (`timestamp`). It builds a date + time:
* `current_date` → today at midnight (e.g. `2025-09-04 00:00:00`)
* `(i || ' day')::interval` → makes an interval of i days.
> `If i=0` → `'0 day'::interval` → 0 days

> If `i=3` → `'3 day'::interval` → 3 days
* `current_date - ...` → subtracts those days → goes backwards in time.
> `i=0` → today

> `i=3` → 3 days ago
* `(j * interval '4 hours')` → shifts forward within that day by 4, 8, 12, etc. hours.
> `j=1` → 04:00

> `j=2` → 08:00

> `j=5` → 20:00

Adding them together gives you a timestamp like `2025-09-02 12:00:00`.

### `round((random() * 10 + 15)::numeric, 2)`

this is the third column (`temperature`). It makes a random decimal:

* `random()` → gives 0.0–1.0
* `* 10` → scales to 0–10
* `+ 15` → shifts to 15–25
* `::numeric` → cast to numeric (so we can round properly)
* `round(..., 2)` → keep 2 decimal places

Example results: `6.42, 22.71, 19.33`

### `from generate_series(0, :days-1) i`

Each `i` = “how many days ago”:
* `i = 0` → today (**current_date**)
* `i = 1` → yesterday (**current_date - 1 day**)
* `i = 6` → 6 days ago

So this part controls the days back.

### `cross join generate_series(1, :per_day) j;`

This generates integers `1 … 5` `if :per_day = 5`.

Each `j` is used to spread readings within a single day.
Here we multiply `j * interval '4 hours'`, so:

* `j = 1 → 04:00`
* `j = 2 → 08:00`
* `j = 3 → 12:00`
* `j = 4 → 16:00`
* `j = 5 → 20:00`

So this part controls the number of readings per day and their spacing.