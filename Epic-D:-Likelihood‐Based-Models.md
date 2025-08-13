[Recent literature](https://arxiv.org/pdf/2505.22332) has explored the generation of _credal sets_ with model classes such as neural networks on the basis of relative likelihood. This epic aims to add an _uncertainty representation_ that consists of models trained using the approach in the aforementioned paper and that predicts credal sets. 
 
### Goals
- Implement an uncertainty representation that can predict credal sets based on a set of models. 
- Implement a training loop that allows the training of models as done in the paper. That is train a number of models until a certain relative likelihood is obtained. 

[This repo](https://github.com/timoverse/credal-prediction-relative-likelihood) can give more clarity regarding the implementation.

### Constraints
- This uncertainty representation should be general. It should be possible to train a model from scratch and use that as the maximum likelihood estimate or to take a good existing model as a maximum likelihood estimate. 
- This representation will have a lot of similarities to the [Ensemble](https://github.com/pwhofman/probly/blob/main/src/probly/representation/ensemble.py) and [CredalEnsembling](https://github.com/pwhofman/probly/blob/main/src/probly/representation/classification/credalensembling.py)