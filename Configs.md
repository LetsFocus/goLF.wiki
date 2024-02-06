# Configs Management
####This Go package provides functionality to load configuration variables from environment files and retrieve them as needed
The NewConfig is used to setup configurations from environment variables 
1.	This function initializes a new configuration.
2. It reads the APP_ENV environment variable to determine the environment (like "dev", "prod", etc.).      
3.	It constructs the path to the .env file based on the environment and if there is no environment by default it will take “.env “. 
4.	It loads the environment variables from the .env file 
 

The Get method in the Config helps  to access environment variables from your code. 

####How to Use:
To utilize this package in a project:

* Import the package: import "github.com/LetsFocus/goLF/configs"
* Create a custom logger.
* Call NewConfig() function with the custom logger.
* Use the Config struct to access configuration values .
