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
````
-- =========================
-- 1) Devices (one per sensor)
-- =========================
insert into devices (device_id, device_name) values
  ('temp_humidity_1', 'temp humidity'),  
  ('pressure_1',      'pressure sensor'),
  ('wind_1',          'wind sensor'),
  ('rain_gauge_1',    'rain gauge'),
  ('dust_1',          'dust sensor'),
  ('co2_1',           'co2 sensor'),
  ('gas_1',           'gas sensor')
on conflict (device_id) do nothing;

-- We’ll use 5 timestamps spaced an hour apart so (device_id, timestamp) stays unique.

-- =========================
-- 2) Temperature (5 readings)
-- =========================
insert into temperature (timestamp, device_id, temperature)
select
  now() - interval '1 hour' * (5 - n),
  'temp_humidity_1',
  round((random() * 10 + 15)::numeric, 2)   -- 15.00–25.00 °C
from generate_series(1,5) as n;

-- =========================
-- 3) Humidity (5 readings) — same device as temperature
-- =========================
insert into humidity (timestamp, device_id, humidity)
select
  now() - interval '1 hour' * (5 - n),
  'temp_humidity_1',
  round((random() * 40 + 40)::numeric, 2)   -- 40–80 %RH
from generate_series(1,5) as n;

-- =========================
-- 4) Pressure (5 readings)
-- =========================
insert into pressure (timestamp, device_id, pressure)
select
  now() - interval '1 hour' * (5 - n),
  'pressure_1',
  round((random() * 20 + 1005)::numeric, 2) -- 1005–1025 hPa
from generate_series(1,5) as n;

-- =========================
-- 5) Wind (5 readings)
-- =========================
-- wind_speed m/s, wind_direction one of: N, NE, E, SE, S, SW, W, NW
insert into wind (timestamp, device_id, wind_speed, wind_direction)
select
  now() - interval '1 hour' * (5 - n),
  'wind_1',
  round((random() * 8 + 0.5)::numeric, 3),  -- 0.5–8.5 m/s
  (array['N','NE','E','SE','S','SW','W','NW'])[(n % 8) + 1]
from generate_series(1,5) as n;

-- =========================
-- 6) Rain gauge (5 readings)
-- =========================
-- total since last reading (mm) — small showers
insert into rain_gauge (timestamp, device_id, rain_gauge)
select
  now() - interval '1 hour' * (5 - n),
  'rain_gauge_1',
  round((random() * 3)::numeric, 2)         -- 0.00–3.00 mm
from generate_series(1,5) as n;

-- =========================
-- 7) Dust (5 readings)
-- =========================
insert into dust (timestamp, device_id, dust)
select
  now() - interval '1 hour' * (5 - n),
  'dust_1',
  round((random() * 120 + 10)::numeric, 2)  -- 10–130 µg/m³ (example)
from generate_series(1,5) as n;

-- =========================
-- 8) CO₂ (5 readings)
-- =========================
insert into co2 (timestamp, device_id, co2_level)
select
  now() - interval '1 hour' * (5 - n),
  'co2_1',
  round((random() * 800 + 400)::numeric, 2) -- 400–1200 ppm
from generate_series(1,5) as n;

-- =========================
-- 9) Gas (5 readings)
-- =========================
insert into gas (timestamp, device_id, gas_level)
select
  now() - interval '1 hour' * (5 - n),
  'gas_1',
  round((random() * 300 + 50)::numeric, 2)  -- 50–350 (arbitrary units/ppm)
from generate_series(1,5) as n;

-- =========================
-- 10) rainfall_measurement (5 readings)
-- =========================
-- This table has no FK; we’ll still tag readings to the rain gauge device.
insert into rainfall_measurement (timestamp, device_id, rainfall_mm)
select
  now() - interval '1 hour' * (5 - n),
  'rain_gauge_1',
  round((random() * 0.8)::numeric, 4)       -- 0.0000–0.8000 mm
from generate_series(1,5) as n;

````