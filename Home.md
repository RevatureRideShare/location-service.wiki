# What Does This Service Consist Of?

## SQL Tables
### Housing Location
* Location_id primary key numeric     
* address1 not null text
* address2 text    
* city not null varchar(50)          
* state not null varchar(50)     
* zip_code not null varchar(10)
* training_location_id (fk training location table) not null text,     
* housing_location_name not null text

### Training Location
* training_location_id primary key numeric     
* training_location_name not null text

## Beans

### Housing Location
* int locationID
* String address1
* String address2
* String city
* String state
* String zipCode
* String housingLocationName
* TrainingLocation trainingLocation

### Training Location
* int trainingLocationID
* String trainingLocationName

### HousingLocation Service
* createHousingLocation(HousingLocation housingLocation)
* deleteHousingLocation(HousingLocation housingLocation) 
* getHousingLocation(int locationID);
* updateHousingLocation(HousingLocation housingLocation)
* getHousingLocationByTrainingLocation(int trainingLocationID);
* getAllHousingLocations();

### TrainingLocation Service
* createTrainingLocation(TrainingLocation trainingLocation)
* deleteTrainingLocation(TrainingLocation trainingLocation)
* getTrainingLocation(int trainingLocationID)
* updateTrainingLocation(TrainingLocation trainingLocation)
* getAllTrainingLocations()

## Controllers

### HousingLocation Controller
* createHousingLocation(@RequestBody(required = false) HousingLocation housingLocation)
* getHousingLocation(@PathVariable("housingID") int housingID)
* getAllHousingLocations()
* getHousingLocationsByTrainingLocation(@PathVariable("trainingLocationID") int trainingLocationID)

### TrainingLocation Controller
* getHousingLocationsByTrainingLocation(@PathVariable("trainingLocationID") int trainingLocationID)
* getAllTrainingLocations()









