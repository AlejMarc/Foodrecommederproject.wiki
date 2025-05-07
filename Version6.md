# Welcome to the Tasty Tracker wiki!

Introduction:

Unhealthy eating habits are a leading cause of global public health issues such as obesity and chronic diseases. Addressing these problems requires innovative approaches to guide individuals toward better food choices. The Healthy Food Recommender System is designed to tackle this challenge by providing users with personalized food recommendations that align with their taste preferences while promoting healthier alternatives. By leveraging advanced machine learning techniques, the system aims to encourage a gradual shift toward sustainable, nutritious diets.

Project Relevance:

Obesity rates and associated health issues are on the rise worldwide, emphasizing the urgent need for solutions that promote healthier eating behaviors. Recommendation systems have proven effective in influencing consumer decisions across various domains, including entertainment and e-commerce. This project extends that concept to nutrition, aiming to improve public health through better dietary choices. As well as increase user awareness of nutritional information available to them. An end goal would be to provide a scalable solution adaptable to diverse dietary needs and cultural preferences.

Some Unique Features:

Personalized Recommendations: For The purpose of making the project more unique, the recommendations will have text generated that explain the reasoning behind the chosen food option. Characteristics are asked from the user to take into consideration when looking what foods to suggest to them. Their personal food preferences and restrictions are core factors, but features like a personas bodily metics and personal food history will help more personalize the experience.

Food Consumption Analysis: There is an interest we have about using OpenAi to help summarize and find patterns in a users food history, to help create a mores specialized recommendation. An example of this system would be like suggesting movies on Netflix or product recommendations on amazon. The further use of Natural Language Processing (NLP) with Openai will help with tasks like creating recommendations with an appropriate analysis.

Interactive Feedback : It's important to know from a users perspective what works and what doesn't. For recommendations, instant feedback and application can help future predictions be more accurate. Recommendations made with OpenAI will be ran through a verification function, to test the accuracy using a reputable food data base. This is to endure that the results are trust worthy and the user is not given misinformation.

OpenAI: OpenAI is being tested for recommendation generation and analysis. Recommendations made by the program are from the local user data and an OpenAI explanation of the nutritional benefits of the recommendation. The prompt used in OpenAI for these recommendations use a person's food history logged onto a database and filters to form the most detail and accurate prompt to use in Open AI. Responses will need further testing for accuracy and reliability.  

Replit: Replit is an online coding platform that allows users to write, run, and share code directly from their web browser. It's widely used for learning, collaboration, and prototyping across various programming languages. For easy web deployment, I used Replit as resource to host the application. 

StreamLit: StreamLit is an open-source Python library that simplifies the process of building and deploying interactive web applications, specifically for data visualization and machine learning workflows. It’s designed for data scientists and developers who want to create powerful, user-friendly apps quickly without needing extensive web development knowledge. For my purposes, StreamLit is what Replit used to easily deploy my web app. The ease of getting my program on a web app was very really nice earlier into the project, it helped get me test the practical functionality of a web app without ever having built a web app. There would be future use of CSS to alter StreamLit's default styling settings, and would prove challenging 

NutritionIX API: I am using the NutritionIX API to get accurate nutrition stats for the food recommendation. It's usually used for logging foods eaten by the user in other apps. In this instance, will be using the API and NuritionIX database to return info for the recommendations made by the application. NuritionIX is trusted by and used in other diet tracking applications for its accuracy, making it a reliable tool to lean on for use in this project. The API can take a text description of a meal and return precise nutritional information, which works very well with how our app operates.

Spoonacular API: Another Tool I'll be using to verify the information given to me by the open model. Similar to the use of nutritionIX, I will be using Spoonacular to provide verified information for the recipe recommendation. For recipes, I'm looking not to just including nutrition stats for recipes, but also cook time and list of ingredients. Spoonacular is a trusted resource for integrate rich food, recipe, and nutrition data into various different applications. It provides over 2,600 ingredients with detailed nutrition data, price information, cooking tips, health insights, substitutions, and unit conversions.
## UI Snapshots
Welcome Page:
![UI](https://github.com/AlejMarc/Foodrecommederproject/blob/main/screenshots/Welcomepage.png)
Food history Page:
![UI](https://github.com/AlejMarc/Foodrecommederproject/blob/main/screenshots/foodhistory.png)
Metrics Page:
![UI](https://github.com/AlejMarc/Foodrecommederproject/blob/main/screenshots/metricpage.png)
Preferences Page:
![UI](https://github.com/AlejMarc/Foodrecommederproject/blob/main/screenshots/preferncepage.png)
Choice Page:
![UI](https://github.com/AlejMarc/Foodrecommederproject/blob/main/screenshots/choicepage.png)

Recommendation and Analysis:

![UI](https://github.com/AlejMarc/Foodrecommederproject/blob/main/screenshots/reciperesult1.png)

![UI](https://github.com/AlejMarc/Foodrecommederproject/blob/main/screenshots/reciperesult2.png)


In the Technology Stack:

Backend: Streamlit

Programming Language: Python

Tools: Replit, NuritionIX API, Spoonacular API

Developer tools: Visual Studio Code, Github, Slack

## User Manual
Tasty Tracker User Manual
Welcome to Tasty Tracker, your personalized food recommendation application! This guide will walk you through each step of using the app to ensure you have a seamless and enjoyable experience.
Table of Contents
Welcome Page
Food History Page
Metrics Page
Preferences Page
Recommendation Page
Result Page

1. Welcome Page
When you first open TastyTacker, you will land on the Welcome Page. Here, you will find an overview of the app and the components required for personalized recommendations. Read through this section carefully to understand what information you’ll need to provide in the subsequent steps.
Components Needed:
Food history
Physical metrics
Dietary preferences and restrictions
Once you are ready, proceed to the next page by clicking Next.

2. Food History Page
On the Food History Page, you will be asked to input your recent food history. This helps the app understand your eating habits and tailor recommendations accordingly.
Steps:
Enter your food history in the provided text box.
Once you’ve completed entering your data, press Command + Enter to save your text changes.
Click the Next button to move to the following page.

3. Metrics Page
The Metrics Page is where you input your physical metrics. This information is essential for generating recommendations that match your nutritional and bodinal needs.
Fields to Complete:
Weight
Height
Sex
Age
Activity level
Steps:
Fill in all the fields with accurate information.
Click Next to proceed.

4. Preferences Page
On the Preferences Page, you can customize your recommendations by specifying dietary restrictions and preferences.
Options to Include:
Allergies (e.g., nuts, gluten, dairy)
Preferred cuisines (e.g., Italian, Indian, vegetarian)
Steps:
Enter any dietary restrictions or preferred cuisines in the input field.
Click Next to move to the final page.

5. Recommendation Page
The Recommendation Page allows you to choose the type of recommendation you want to receive.
Options:
Food Item: Get a specific food suggestion.
Recipe Option: Receive a recipe for a dish.
Steps:
Select your preferred option.
Click the Generate Recommendation button to proceed to the result page.

6. Result Page
On the Result Page, you will find your personalized food recommendation along with detailed information about the suggested item or recipe.
Details Provided:
Name of the food or recipe
Nutritional information
Recipe steps (if applicable)
Enjoy exploring new culinary options tailored just for you!

Thank you for using Tasty Tracker! 


About the Developers: Is a grad student at Loyola Marymount University.

Upcoming Updates: Adjustments to new direction. The future uses of food data bases to better train our model for better recommendation. Application of Graph Neural Networks to a more refined model.

Future developments Refine how we use OpenAI and see which approach is our overall approach. Customize the UI to be more user-friendly.