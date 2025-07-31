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


