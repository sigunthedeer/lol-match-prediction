# Can Early Game Stats Predict the Winner in League of Legends?

> Every League player has a gut feeling about what wins games. I tested mine 
> against 9,879 Diamond-ranked matches - and the data challenged what I thought I knew.

![Objective Win Rates](objective_winrates.png)

## The Question

Using only the first 10 minutes of a match, can we predict who wins? And which 
early objective - First Blood, First Tower, First Dragon, or First Baron - 
matters most?

## Key Findings

- **First Tower is king**: teams that take it win 73.7% of the time - more than 
  First Baron (59.5%), which most players consider the game-defining objective
- A **logistic regression model predicts winners with 73.2% accuracy** from 
  10-minute stats alone
- **`blueDragons` appeared as the top model feature - but this is a confounding 
  variable, not a cause.** Teams that secure dragons are already coordinated and 
  ahead; dragons reflect dominance rather than create it

## Why This Project Matters

It demonstrates the difference between correlation and causation - anyone can 
run a model, but explaining *why* a feature is predictive (and when it's 
misleading) is the actual skill.

## Tools Used

Python · pandas · matplotlib · seaborn · scikit-learn

## Dataset

League of Legends Diamond Ranked Games (Kaggle) - 9,879 matches, public domain.