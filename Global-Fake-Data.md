# Setting up env file
Make sure you create a .env file in the root of the fullstack folder of the project 

<img width="270" height="834" alt="image" src="https://github.com/user-attachments/assets/95a505e2-3014-4b36-a864-38ff6c1f5dd7" />

Add this to your .env file
```
DATABASE_URL=postgres://postgres:password@localhost:5432/local_db
NEXT_PUBLIC_API_BASE_URL=http://localhost:3000/
```
.env files do not get commit to git so to make you life easier you can create a .env.example file in the same place with that code and it'll get committed.

