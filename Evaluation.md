# Evaluation

## pMatch2perm

```
X1 = pMatch2perm(pMatch)
X2 = pMatch2perm(jMatch)
```
### Inputs
* pMatch: numpy array of pairwiseMatches

### Outputs
* M: numpy array

## evalMMatch

```
o1, p1, r1 = evalMMatch(X1, X0)
o2, p2, r2 = evalMMatch(X2, X0)
```
### Inputs
* X: matching results, numpy array
* Xgt: ground truth, numpy array

### Outputs
* overlap: float
* precision: float
* recall: float