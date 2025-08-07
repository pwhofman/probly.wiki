# General
- Weighting of Epics (first see what we have)


# Epics

## (A) Adding Jax Implementation
- + proof of usability
- super hard
- Blocker: multi library support needed
- TODO: let's get back to this after 
- Comment: we can break this down (e.g. Jax only for dropout)
- Discussion: Come back

## B) Adding Visualization Support
- for different representation and measures
- open topic -> one can go into different directions
- example: set-based visualizations, credal-sets
- selling point of Repo
- Blocker: color sheme
- Discussion:
  - This is where we need to involved
  - Good Epic which we can extend

## C) Synthetic and Simple Scenario for Comparison
- comparing "true representations"
- controlled environments
- always very simple, interpretable, and reusable

## D) Likeliehood-Based Models (Credal set models)
- rather straightforward where they implement a paper we have
- we have research code they can look at
- implementation is simple, but we need to think before how do we implement training 
- training loop would look different

## E) Bayesian Models and Improve Them
- Paul has 2-3 things what you can do 
  - add different distributions (Laplace instead of gaussian)
  - offer last layer support
  - consider different priors and also different approximations of covariance matrix
- general take paper and implement
- TODO: find the paper and think what to take

## F) Graph-Uncertainty
- implement Clemens stuff (closely related to evidential deep learning)
- other papers exist that one can implement
- a bunch of papers: do something
- focus only on torch and torch-geometric support

## G) Evidential Support
- implement different evidential models

## H) Conformal Training
- train the classifier already in a "conformal way", which works classification and regression
- loss functions -> train normally
- many non-conformity scores
- TODO: have something conformal in probly
- TODO: extend the vanilla conformal library 

## I) Calibration
- TODO: fill up

## J) Laplace
- TODO: think

## K) OOD Detector
- 

## L) Active Learning
- 

## M) Support Gaussian processes
- torch-gp
- sklearn

## Sklearn Support
- TODO: find out how

## Statistical Test Model-Free
- TODO: find out what-ever


## Metrics / Scores for Uncertainty
- TODO: Think 
- linked to synthetic dataset
- Paul: ROAUC-Curves, First-order-data metrics, OOD (CIFAR-10 + CIFAR-10-C), Efficiency, Coverage )
- CIFAR-10 vs CIFAR-10-C: You have a nn on CIFAR-10 and you bring probly representations ... go and check weather you perform well in OOD on both CIFAR-10 and CIFAR-10-C -> Paul: Think what the students would need to add (if we have all of it already, then lets show it)

## Datasets `probly.data`
- Collect a repository of datasets that are interesting to evaluate stuff on
- TODO: Think what do want: What kind of datasets do we want to support. 

## Generator for first order Data
- a) Multiple annotators in the data
- b) Student Teacher
- relatively straight-forward for the students

# What to do 

## Multi-Library
- lazy imports (don't break when I do not have torch installed / sklearn) -> will change strucutre
- API: how do we do the routing from
- Composability will not be tackled now
- example: TorchLightning

## Do want to support training
- we should support training stuff: there are a lot of methods where traning is essential
- Clemens: don't necessarily want to have a .fit/.train on our representations -> overloading
- Clemens: more honest: we have our losses links -> REZEPT
- Ali: More Valuable part of probly is the explanation of how to something
- TODO: We need one example for the SEP

## Fixing the representations we give
#### Paul
- Representations should be more like a lumpy array: representations can have different shapes and forms (second-order), can have a lot of additional information
- shared data types are cool to use here and there
- Representation class object could do this
- make it very easy for an advanced user to transform class to data ... expose interact structure maybe

#### Clemens
- in general agree, just return tensor/jax does not scale
- data class might be too restrictive
- maybe nice: models return living on the gpu and we do not need to convert
- a) jaxRepresentatin, torchrepresentation
- b) magic box class
- very easy to get back to the raw data structures
- depends on what we settle with multi-library support


- TODO: Think about what would we like to have combined.


#### Solutions:
- hugginface idea (pt, tf, np)
- everything is a dict lol

## Further
- Evidential
- conformal
- calibration
- ood
- active learning
- metrics for uncertainty "probly.score" (