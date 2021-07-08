# Optimizer's effect

Different optimizers do produce different kind of results which can't be handled similarly and saved to the same database. This is why there exists inheritance. See the [[Architecture]] to view the structure.

## Run

The class [Run](https://github.com/quantum-ohtu/WebMark2/blob/main/qleader/models/run.py) is an __abstract__ class that specifies that there has to be a date time field ```created``` (when the run has happened). It also specifies ordering to be based on that.

## RunScipy

This class is also __abstract__. It initializes fields for results that use a scipy optimizer. More about which exact fields are the same for the scipy optimizers can be found at [run_scipy.py](https://github.com/quantum-ohtu/WebMark2/blob/develop/qleader/models/run_scipy.py) where the RunScipy is defined.

The following classes inherit RunScipy (which inherits Run) and those can be found from the same file.

* RunScipyNelderMead
  * The Run that uses _Nelder-Mead_ optimizer that is scipy based.

* RunScipyBFGS
  * The Run that uses _BFGS_ optimizer that is scipy based.

* RunScipyLBFGSB
  * The Run that uses _L-BFGS-B_ optimizer that is scipy based. See that the model has same fields as the RunScipyBFGS but it is an own class for now. There might be some differencies so refactoring has not been done yet.

* RunScipyCOBYLA
  * The Run that uses _COBYLA_ optimizer that is scipy based.

More information can be found from [Tequila's repository](https://github.com/aspuru-guzik-group/tequila). Moreover, the implementations are based on tequila's actions. See the [optimizer_scipy.py](https://github.com/aspuru-guzik-group/tequila/blob/master/src/tequila/optimizers/optimizer_scipy.py)




