# Documentation

Documentation is entirely missing, it would be great to have:

- Real life examples
- Full documentation on all methods

# Tests & refactoring

Unit tests are missing from the main methods of the model. Due to the way the code work at the moment however it will be a bit complicated to write tests; so a refactoring will probably be beneficial (especially in the fitting and prediction part of the code to decouple model logic and model chores).

The refactoring & decoupling could be especially beneficial for the migration to pymc4 which will be much different from pymc3.

# Features

The following features are currently missing and contributors should feel welcome to contribute:

- Logistic growth
- Automatic seasonality detection (i.e. time series is at least 1 year -> auto add yearly seasonality)
- Robust holidays management (see the original prophet's)
- Better plotting of the various components