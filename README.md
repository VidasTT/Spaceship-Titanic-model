# DS.v2.5.3.3.5

# Spaceship Titanic - Passenger Transport Prediction

This project is a machine learning solution for the [Kaggle Spaceship Titanic competition](https://www.kaggle.com/competitions/spaceship-titanic). The goal is to predict whether a passenger was transported to another dimension based on various features like age, spendings, cabin location, and etc.

## Project Structure

- `train.csv` – Training data with passenger features and the target (`Transported`).
- `test.csv` – Test data used for submission (without `Transported`).
- `submission.csv` – Final predictions to be submitted to Kaggle.
- `titanic_prj.ipynb` – Main file

##  Problem Description

A spaceship has disappeared through a wormhole, and the company needs to identify which passengers were transported. Using the available data, this project builds predictive models to infer the likely outcome (`Transported`: True or False).


## Features Used

Key features used in this project include:
- PassengerId	
- HomePlanet	
- CryoSleep	
- Cabin	
- Destination	
- Age	
- VIP	
- RoomService	
- FoodCourt	
- ShoppingMall	
-S pa	
- VRDeck	
- Name	
- Transported

## Feature Engineering

Custom features added to improve model performance:

- Part_Expense - combined RoomService + Spa + "VRDeck, which had giggest probality not to be transported
- Deck, CabinNumber, Side, Cab_deck, extracted from cabin ID
- Passen_group, Fam_ID, Family - analyzed family members who were transported together
- Transp_cab, Numb_bin, Numb_bin_start, Transp_cab_zone_avg - given weight to transported cabins and surounding cabins

## Models Used

Ensemble-based machine learning models were trained using pipelines:

- Random forest
- Catboost
- XGBoost
- VotingClassifier

## Output

The final submission file (`submission.csv`) includes:
PassengerId,Transported
0013_01,True
0018_02,False

## Performance enhancement
- More function usage
- Additional feature engineering for finding features showing stronger relation with transported people