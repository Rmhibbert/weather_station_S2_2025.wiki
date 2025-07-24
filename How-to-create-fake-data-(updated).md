## Creating Fake data
1. Open docker so that its running in the background 
2. You need to change the .env file in fullstack directory to the following:

```
DATABASE_URL=postgres://postgres:password@localhost:5432/local_db
NEXT_PUBLIC_API_BASE_URL=http://localhost:3000/
```

3. open a git bash terminal and cd into fullstack ```cd fullstack/```
4. Run ```docker --version```  this just checks if you have docker installed
5. ```docker pull postgres```  downloads latest PostgreSQL image.
6. In the docker terminal run ```docker run --name local_postgres -e POSTGRES_PASSWORD=password -d -p 5432:5432 postgres``` to start PostgreSQL container 
7. in the docker terminal you can run ```docker ps``` to check if the container is running
8. In a git terminal in vs code run ```docker exec -it local_postgres psql -U postgres``` This opens the PostgreSQL interactive shell
9. to create your local database enter in the PostgreSQL interactive shell ```CREATE DATABASE local_db;```
10. to enter your data base ```\c local_db```

Once you are in the database, copy the schema and functions below and past it into the db.

## Schema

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
 
Next use chatgpt to generate fake data. To do this, copy and paste the schema and functions mentioned before and ask for fake data for temperature and humidity. 

It should look something like this:

```
INSERT INTO temperature (timestamp, device_id, temperature)
SELECT 
    NOW() - INTERVAL '1 hour' * n, 
    'temp-humidity', 
    ROUND((RANDOM() * 20 + 10)::numeric, 2)
FROM generate_series(1, 100) n;
```
continue to do this for all the other tables. 

npm run dev and the front end should didplay fake data
