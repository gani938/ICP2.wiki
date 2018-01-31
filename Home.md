### Objective
To create a single page web application. 

### Feature
The web application takes two text fields, state code and city. On passing these values, it will show the weather details of that city.

### Steps
1. create two text fields and store them in variables.
2. create a button which shows output upon clicking.
3. On clicking the button, make a REST api call to google web service.
4. The response will be a JSON containing all the weather information.
5. Filter the JSON for the required fields and show them in the UI.

### Sample Input
![inout](https://github.com/gani938/ICP2/blob/master/documentation/input.PNG)

### sample output
![output](https://github.com/gani938/ICP2/blob/master/documentation/output.PNG)

### Sample Code Snippet

var app = angular.module('weatherApp', []);
app.controller('weatherCtrl', function($scope, $http) {
  $scope.weatherDetailsFn = function() {
    var state = document.getElementById("state").value;
    var city = document.getElementById("city").value;
    var query = "http://api.wunderground.com/api/AIzaSyDOasu8dSjI5o39PEvS-Zy1UI8nJAt0WuU/conditions/q/" + state + "/" + city + ".json";
    $http.get(query)
    .then(function(response) {
      var weatherData = response.data.current_observation;  
      $scope.WeatherDetails = [];   
      $scope.WeatherDetails.push({name:"temperature", value:weatherData.temperature_string});
      $scope.WeatherDetails.push({name:"wind", value:weatherData.wind_string});
      $scope.WeatherDetails.push({name:"pressure", value:weatherData.pressure_mb});
      $scope.WeatherDetails.push({name:"humidity", value:weatherData.relative_humidity});          
      return $scope.WeatherDetails;        
    });    

  }
});
