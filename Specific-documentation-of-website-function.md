# The Geolocation
The site uses the inbuilt geolocation in JavaScript navigator.geolocation.getCurrentPosition() to get the user location, this only works on connections deemed "secure" by JS, HTTPS, and 'file' being among them. Sadly, the server does not currently support HTTPS and so doesn't work. It does work if you download the site and access the file directly.

# The Math
## The Constants
First it gets all the needed values from the site inputs, then it calculates several necessary variables. Those being:

### maxRunTimeSec: 

This is the maximum run time of the battery. Amp = Watt / volt and thus we get the max run time by dividing The max amp hours of the battery by the amperage of the motor (batAmpHr / (batWattage / batVoltage)), this gives the run time in hours, we multiply this by 60^2 to get the run time in seconds.

### maxUpHillDistMetre: 
This is the maximum travel distance uphill that the bike can travel. 

We simply convert the speedUpHill variable from km/h to m/s and then multiply this by maxRunTimeSec.

The site asks the user their average speed uphill, this is because it is not within my current ability to calculate the max speed of the given motor uphill. One big reason this is not a feature is because this calculation requires data on the motor that most users will not even have access to (here is an example of this calculation done properly https://www.ebikes.ca/tools/simulator.html), thus, simply asking is the most practical solution.

### maxUpHillDist:
This is simply maxUpHillDistMetre converted to Earth Degrees. I here use a handy cheat. It just so happens that 111 111 meters is just about equal to one degree of longitude. Thus we divide the maxUpHillDistMetre by 111 111.

## The Circle
Next, it plots out a circle with the radius of the estimated maximum range of the bike from the center given to the function. 

A point on a circle with a given radius can be calculated with one simple equation:

x = cx + r * cos(a)

y = cy + r * sin(a)

Where cy and cx is the center of the circle, r is the radius and a is the angle of the point.

The code iterates through a given number of points on a circle. For each point on the circle, we define a point in latitude and longitude and push this to an array which stores all the points on the circle.

Each point is defined as:

`{`

`lat: centreLatLng.lat + maxUpHillDist / 2 * (effortLvl / 100 + 1) * Math.cos(2 * Math.PI / pointsOnCircle * i),`

`lng: centreLatLng.lng + maxUpHillDist / 2 * (effortLvl / 100 + 1) * Math.sin(2 * Math.PI / pointsOnCircle * i)`

`}`

The radius is equal to maxUpHillDist / 2 * (effortLvl / 100 + 1), here I divide the maxUpHillDist by 2 because we are calculating the maximum back and forth range, this is multiplied by the level of effort the user puts in, measured from 0-100, if the effortlvl is 0 no effort is given, if it's 100 the range is doubled.

JS Math.cos() and Math.sin() use radians and thus we measure the angle in PI. Because we are iterating through a series of points on a circle, we define the angle as 2 PI divided by the number of points on the circle times points index.

# The Hard Bit
We now come to the complicated part. Here we go through each point on the circle, get directions from google from the center to the point, check if this distance is too far or too short, readjust the point and try again until the route is within 100 meters of our estimated maximum range.

The points viability is checked by seeing how hilly the route is, this is simply done by checking each meter on the route and checking if it goes up by 100 cm, if the route exceeds or falls short of the maximum range by more than 100 meters, the points position is adjusted by the excession. 

This is meant to be encapsulated in an if else that checks if the request limit has been reached and waits a few seconds then tries again, this doesn't work.