Welcome to the Foodrecommederproject wiki!

Introduction:

Unhealthy eating habits are a leading cause of global public health issues such as obesity and chronic diseases. Addressing these problems requires innovative approaches to guide individuals toward better food choices. The Healthy Food Recommender System is designed to tackle this challenge by providing users with personalized food recommendations that align with their taste preferences while promoting healthier alternatives. By leveraging advanced machine learning techniques, the system aims to encourage a gradual shift toward sustainable, nutritious diets.

Project Relevance:

Obesity rates and associated health issues are on the rise worldwide, emphasizing the urgent need for solutions that promote healthier eating behaviors. Recommendation systems have proven effective in influencing consumer decisions across various domains, including entertainment and e-commerce. This project extends that concept to nutrition, aiming to improve public health through better dietary choices. As well as increase user awareness of nutritional information available to them. An end goal would be to provide a scalable solution adaptable to diverse dietary needs and cultural preferences.

Some Unique Features:

Personalized Recommendations: For The purpose of making the project more unique, the recommendations will have text generated that explain the reasoning behind the chosen food option. Characteristics are asked from the user to take into consideration when looking what foods to suggest to them. Their personal food preferences and restrictions are core factors, but features like budget and time of day will help more personalize the experience.

Food Consumption Analysis: There is an interest we have about using a Graph Neural Network, to help identify the users eating patterns and predict the users interests. An example of this system would be like suggesting movies on Netflix or product recommendations on amazon. The further use for GNN in Natural Language Processing (NLP) will help with tasks like text classification or machine translations.

Interactive Feedback Loop: Allows users to provide feedback in app, and adjust recommendations accordingly. Constant refinement through user feedback will improve the system’s accuracy over time. It's important to know from a users perspective what works and what doesn't. For recommendations, instant feedback and application can help future predictions be more accurate.

OpenAI: OpenAI is being tested for recommendation analysis. For recommendations made by the program from the local user data base, they are pair with an OpenAI explanation of the nutritional benefits of the recommendation. OpenAI is also being tested as a way to generate a response with out the use of a data base.

UI Snapshots:
![UI](https://github.com/AlejMarc/Foodrecommederproject/blob/main/pp2img1.png)

User Input Prompt:

![UI](https://github.com/AlejMarc/Foodrecommederproject/blob/main/pp2img4.png)

OpenAI Analysis:

![UI](https://github.com/AlejMarc/Foodrecommederproject/blob/main/pp2img5.png)


In the Technology Stack:

Backend: Flask

Programming Language: Python

Tools: Replit Agent

Developer tools: Visual Studio Code, Github, Slack

User Manual

Run the app.py file. Then in another terminal window run for example, $ curl -X POST http://127.0.0.1:5000/recommend -H "Content-Type: application/json" -d '{ "user_input": "I had a cheeseburger and fries", "allergies": ["dairy"], "preferences": ["vegan", "low-carb"] }'

About the Developers: Is a grad student at Loyola Marymount University.

Upcoming Updates: Adjustments to new direction. The future uses of food data bases to better train our model for better recommendation. Application of Graph Neural Networks to a more refined model.

Future developments Refine how we use OpenAI and see which approach is our overall approach. Customize the UI to be more user-friendly.