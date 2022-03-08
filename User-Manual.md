# Installing/Deploying DineSmart


# Using DineSmart

## Creating an Account

The user is directed to create an account if they have not already. The user sets their email and password. They also provide their name and location, which are used to automatically create a UserProfile. 

![IMG_4002](https://user-images.githubusercontent.com/48425553/157176665-562f27eb-0d5b-4f27-8fc2-369bc3eff379.jpeg)

## Login

Once a user has an account, they can use their email and password to log in. All user profile data is saved, including past reviews. 

![IMG_3560](https://user-images.githubusercontent.com/48425553/157176676-892eff03-7081-4c6e-a1ac-9a088583849f.jpeg)

## User Profile Home Page

Users can view their profile data, including their past reviews.

![IMG_4626](https://user-images.githubusercontent.com/48425553/157176723-56e275a0-0871-4526-9a31-af98371ba2a9.jpeg)

## Browse Restaurants
The user can select a location, date, cuisine, and size of party and view a list of restaurants that satisfy the query. Available reservation times are also supplied for each restaurant, and links to make the booking are provided.

![IMG_4741](https://user-images.githubusercontent.com/48425553/157176773-05c7f7b9-1fc9-4eab-a89b-05625cbf4dcd.jpeg)

## Add Review
Users can add their own review for a restaurant, consisting of a rating from 1-5 and text content. 

![IMG_4095](https://user-images.githubusercontent.com/48425553/157177201-0b9415ef-5fbb-439d-93ad-620ce21241a8.jpeg)

## View Restaurant Reviews
Users can view reviews left by other users for a restaurant.

![IMG_3502](https://user-images.githubusercontent.com/48425553/157177499-47d7d224-17d2-4af9-8a42-4fb2e8174461.jpeg)

# Installation and Local Deployment

## Clone Repository

```
git clone https://github.com/cs130-w22/Group-A7.git
```

## Install Requirements

``` 
cd frontend 

npm install

cd ../backend

pip install -r requirements.txt
```

## Migrate Database Models

```
python3 manage.py makemigrations
python3 manage.py migrate
```

## Run Backend Server
 
```
python3 manage.py runserver
```

## Run Frontend
 
In a new terminal, 

```
cd ../frontend
npm start
```

This should redirect you to a webpage running on the local machine.
