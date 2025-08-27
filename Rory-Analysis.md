### Current repo findings
The file structure has repeated names in different locations and it is clear which was the previous group and which was the original, all the new code is located in 1 folder which repeats file names of the previous group.

Large parts of the site are hardcoded, the today forecast and the more conditions, these are reliant on a dummy data file which is separate to the docker database for localhost.

When the page refreshes the data changes more a bit to some default data which is hardcoded when the docker is connected, and when the docker is not these values will keep displayed.

Everything has a default value which is not good for example 

 // Get latest temperature value (fallback to 20°C if unavailable)
  const latestTemperature = tempQuery.data?.at(-1)?.avg_temperature ?? "20";

Possible issues from original site

Unable to create new pages
locating the correct location of the api data eg. temp


### Old 2024 repo findings
The api calls don't allow the data to be accessed freely and i assume the get requests are for creating graphs

Everything is in 1 page

I can access the individual data sets using postman

<img width="841" height="366" alt="image" src="https://github.com/user-attachments/assets/726d83f7-7838-4b2b-8602-e06570661568" />


This can also be fetched in the code and displayed

<img width="325" height="196" alt="image" src="https://github.com/user-attachments/assets/d2b69c07-e642-46db-b337-2e418c88a55d" />
<img width="330" height="62" alt="image" src="https://github.com/user-attachments/assets/6ddbafc5-5714-4cdd-a27a-dbd30917a0f7" />
<img width="1854" height="308" alt="image" src="https://github.com/user-attachments/assets/2219fdf1-da0a-49cf-a45f-93009a2c7290" />


### Outcome/key findings
The main takeaway was the removal of the "LIMIT 1" inside the api get requests which was limiting our fetches to only 1 piece of data, this was key to allowing us to access whatever data we needed on each page. see screenshot below.

<img width="460" height="140" alt="image" src="https://github.com/user-attachments/assets/c6b2ef82-9718-4290-bfc5-48df648214dd" />

!UPDATE!
The sorting order should still be DESC not ASC. This is being addressed in this ticket now.
https://github.com/Rmhibbert/weather_station_S2_2025/issues/31

