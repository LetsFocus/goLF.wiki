# Configs Management
The NewConfig is used to setup configurations from environment variables 
1.	It reads the APP_ENV environment variable to determine the environment (like "dev", "prod", etc.).
2.	It constructs the path to the .env file based on the environment and if there is no environment by default it will take “.env “. 
3.	It loads the environment variables from the .env file using godotenv.Load
 

The Get method in the Config helps  to access environment variables from your code. 
