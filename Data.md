### In response to the following prompt:
> Describe the data that you will be using to solve the problem or execute your idea. Remember that you will need to use the Foursquare location data to solve the problem or execute your idea. You can absolutely use other datasets in combination with the Foursquare location data. So make sure that you provide adequate explanation and discussion, with examples, of the data that you will be using, even if it is only Foursquare location data.

## Data
#### Sources
* The data set will be from https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-DS0701EN-SkillsNetwork/labs/newyork_data.json
* Geopy will be used to grab latitude and longitude data
* The Foursquare API will be used to explore locations in New York.
#### Example
Once we obtain the nearby venue data for each neighborhood using Foursquare, we will eliminate any rows falling in a category with the word 'restaurant' as well as pull a list of all the categories containing 'store' so we can eliminate any obviously non-family-friendly categories such as 'Beer Store'. The final list of categories will resemble a list of stores, museums, aquariums, art galleries, parks, and other family-friendly locations that will be fit for any family of tourists.

All of the categories pulled into the 'non-family-friendly' list will be used to determine which neighborhoods are the most densely packed with non-family-friendly activities, and therefore should be avoided by anyone looking to maximize their time spent in family-friendly locations!

The neighborhoods that are the most densely packed with these types of locations will be analyzed in further details (e.g., using a cluster analysis).