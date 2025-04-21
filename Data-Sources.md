<html>
<body>
<h2>📊 Data Sources &amp; Collection Methods</h2>
<p>BreatheEasy integrates both <strong>primary (indoor)</strong> and <strong>secondary (external)</strong> data sources to provide a comprehensive view of air quality and environmental comfort.</p>
<hr>
<h3>🔹 Primary Data Sources (Indoor)</h3>

Sensor | Data Collected | Device Used
-- | -- | --
PMS7003 | PM2.5, PM10 (μg/m³) | ESP32 / KidBright
KY-015 | Temperature (°C), Humidity (%) | ESP32 / KidBright

<h4>➡️ Collection Method:</h4>

Sensors are connected to a microcontroller (ESP32/KidBright).

Data is transmitted in real-time via serial or MQTT to a Node-RED instance.

Node-RED forwards structured JSON to the FastAPI backend using HTTP POST.
<hr>

<h3>🔹 Secondary Data Sources (Outdoor & Environmental)</h3>

Source | Data Collected | Access Method
-- | -- | --
AQICN API | PM2.5, PM10, AQI Index (Outdoor) | REST API (api.waqi.info)
OpenWeatherMap | Temperature, Humidity, Wind Speed | REST API (api.openweathermap.org)

<h4>➡️ Collection Method:</h4>

APIs are called periodically using scheduled tasks (cron jobs or Node-RED timers).

Responses are parsed and stored in the aqicn and weather tables respectively.

Data is used for comparison and as input features in ML models.

<hr>
<h3>📦 Data Table Overview</h3>

Table Name | Purpose
-- | --
SensorData | Stores indoor readings from PMS7003 & KY-015
project_aqicn | Stores historical outdoor AQI data from AQICN
project_weather | Stores hourly weather from OpenWeatherMap

<hr>
<h3>🧠 Integration with ML Models</h3>
<ul>
<li>
<p>Historical data is used to <strong>train models</strong> for forecasting air quality trends.</p>
</li>
<li>
<p>ML models use features like:</p>
<ul>
<li>
<p>PM2.5, PM10</p>
</li>
<li>
<p>Temperature, Humidity, Wind Speed</p>
</li>
<li>
<p>Time-based features (hour of day, day of week)</p>
</li>
</ul>
</li>
</ul>
</body>
</html>


