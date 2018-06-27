
Process: for each executable .py file, meld-compare it to the original I did, and then run both in py2 and py3

steps for each executable file:

1. run "futurize" on newest file and output results
    - if major "old_div" suggestion made, **save where this is suggested**: filename and actual file contents suggested, in separate file, so can ask Matt about each of these for integer division. 
2. compare old vs new files in meld
    - also compare *this* to the futurize suggestions.
3. when things look fine, run new edited file in both py2 and py3. 

This will be a bit painful but should be pretty thorough.    



Here are all python files from newest version of HARK. I will basically go through each major chunk and make sure that 

- [ ] ./HARK/setup.py
    - note: doesn't seem to run on own without error in either py2 or py3 -- nto sure if supposed to
    - follow up with others.

- [x] ./HARK/HARK/
    - [x] estimation.py
    - [x] interpolation.py
    - [x] core.py
    - [x] parallel.py
    - [x] simulation.py
    - [x] __init__.py
    - [x] utilities.py

- [ ] ./HARK/HARK/ConsumptionSaving/
    - [ ] ConsIndShockModel.py
    - [ ] ConsAggShockModel.py

- [ ] ./HARK/HARK/ConsumptionSaving/Demos/
    - [ ] Fagereng_demo.py
    - [ ] MPC_credit_vs_MPC_income.py
    - [ ] Chinese_Growth.py
    - [ ] NonDurables_During_Great_Recession.py
    - [ ] __init__.py

- [ ] ./HARK/HARK/ConsumptionSaving/
    - [ ] ConsMarkovModel.py
    - [ ] ConsumerParameters.py
    - [ ] TractableBufferStockModel.py
    - [ ] ConsRepAgentModel.py
    - [ ] ConsGenIncProcessModel.py
    - [ ] ConsMedModel.py
    - [ ] RepAgentModel.py
    - [ ] __init__.py
    - [ ] ConsPrefShockModel.py

- [ ] ./HARK/HARK/ConsumptionSaving/ConsIndShockModelDemos/
    - [ ] Try-Alternative-Parameter-Values.py
    - [ ] __init__.py

- [ ] ./HARK/HARK/FashionVictim/
    - [ ] FashionVictimParams.py
    - [ ] FashionVictimModel.py
    - [ ] __init__.py

- [ ] ./HARK/HARK/SolvingMicroDSOPs/
    - [ ] SetupSCFdata.py
    - [ ] EstimationParameters.py
    - [ ] StructEstimation.py
    - [ ] __init__.py

- [ ] ./HARK/Documentation/conf.py

- [ ] ./HARK/HARK/cstwMPC/
    - [ ] cstwMPCold.py
    - [ ] cstwMPC.py
    - [ ] SetupParamsCSTWold.py
    - [ ] MakeCSTWfigs.py
    - [ ] SetupParamsCSTW.py
    - [ ] MakeCSTWfigsForSlides.py
    - [ ] __init__.py

- [ ] ./HARK/HARK/cAndCwithStickyE/
    - [ ] StickyEmodel.py
    - [ ] StickyE_NO_MARKOV.py
    - [ ] StickyE_MAIN.py
    - [ ] StickyEtools.py
    - [ ] StickyEparams.py
    - [ ] __init__.py

- [ ] ./HARK/Testing/
    - [ ] MultithreadDemo.py
    - [ ] ModelTesting.py
    - [ ] HARKutilities_UnitTests.py
    - [ ] Comparison_UnitTests.py
    - [ ] TractableBufferStockModel_UnitTests.py









