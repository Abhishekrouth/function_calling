# Function calling with the Gemini API

## weather.py: 
            It uses openweathermap API key and predict the weather of the 
            location. Returns: temperature, humidity and weather codition.

### Features: 

* weather_function: Defines the function schem that Gemini uses.
                  It has one parameter location (string)

* def get_current_weather: Defines the function that executes locally

* contents: This is recieved by Gemini as an input

* load_dotenv: to load the api_key from .env file


## calc.py:
          It calculates sum of two numbers using Gemini and a local function
    
### Features: 

* addition_func: Gemini schema. It contains two parameters num1 and num2.

* def addition: A local function that is called by Gemini

        
## Technologies uses:

1. Function calling feature of Gemini
2. Openweathermap API key
3. genai.Client
4. load_dotenv

### Output:

![alt text](images/Output.png)