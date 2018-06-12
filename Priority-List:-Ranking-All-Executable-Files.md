A simple list of priorities of HARK Py2 & Py3 compatability. 

Below I have a list of all executable code in HARK.

Please assign a value from 0 (highest priority) to 9 (lowest priority) in the parentheses for each bit of code, or "na" if it is not applicable (eg. if the file has already been converted or not one that needs converting). 

Note that many of the "core" (tool and model) modules will naturally be updated quite early as a consequence of working on the "applications" modules. 

Here's the list of all executable files, with a few filled in, semi-organized by major directory. (Note: there is probably a nicer way to organize this but this way is fast and 'get the job done;' time better spent on code.)


- ( ) ./
    - ( ) ./HARKsimulation.py
    - ( ) ./HARKinterpolation.py
    - ( ) ./HARKcore.py
    - ( ) ./HARKparallel.py
    - ( ) ./HARKutilities.py
    - ( ) ./HARKestimation.py

- ( ) ./cstwMPC/
    - ( ) ./cstwMPC/cstwMPCold.py
    - ( ) ./cstwMPC/cstwMPC.py
    - ( ) ./cstwMPC/SetupParamsCSTWold.py
    - ( ) ./cstwMPC/MakeCSTWfigs.py
    - ( ) ./cstwMPC/SetupParamsCSTW.py
    - ( ) ./cstwMPC/MakeCSTWfigsForSlides.py
    
- ( ) ./Testing/
    - ( ) ./Testing/MultithreadDemo.py
    - ( ) ./Testing/ModelTesting.py
    - ( ) ./Testing/HARKutilities_UnitTests.py
    - ( ) ./Testing/Comparison_UnitTests.py
    - ( ) ./Testing/TractableBufferStockModel_UnitTests.py

- (na) ./SolvingMicroDSOPs/
    - (na) ./SolvingMicroDSOPs/SetupSCFdata.py
    - (na) ./SolvingMicroDSOPs/EstimationParameters.py
    - (na) ./SolvingMicroDSOPs/StructEstimation.py

- ( ) ./FashionVictim/
    - ( ) ./FashionVictim/FashionVictimParams.py
    - ( ) ./FashionVictim/FashionVictimModel.py

- ( ) ./ConsumptionSaving/
    - ( ) ./ConsumptionSaving/ConsIndShockModel-Demos/Try-Alternative-Parameter-Values.py
    - ( ) ./ConsumptionSaving/ConsMarkovModel.py
    - ( ) ./ConsumptionSaving/ConsIndShockModel.py
    - ( ) ./ConsumptionSaving/Demos/Fagereng_demo.py
    - ( ) ./ConsumptionSaving/Demos/MPC_credit_vs_MPC_income.py
    - ( ) ./ConsumptionSaving/Demos/Chinese_Growth.py
    - ( ) ./ConsumptionSaving/Demos/NonDurables_During_Great_Recession.py
    - ( ) ./ConsumptionSaving/ConsumerParameters.py
    - ( ) ./ConsumptionSaving/TractableBufferStockModel.py
    - ( ) ./ConsumptionSaving/ConsRepAgentModel.py
    - ( ) ./ConsumptionSaving/ConsGenIncProcessModel.py
    - ( ) ./ConsumptionSaving/ConsAggShockModel.py
    - ( ) ./ConsumptionSaving/ConsMedModel.py
    - ( ) ./ConsumptionSaving/RepAgentModel.py
    - ( ) ./ConsumptionSaving/ConsPrefShockModel.py

- ( ) ./Demos/
    - ( ) ./Demos/ConsIndShockModel_Try-Alternative-Parameter-Values.py

- (9) ./cAndCwithStickyE/
    - ( ) ./cAndCwithStickyE/StickyEmodel.py
    - ( ) ./cAndCwithStickyE/StickyE_NO_MARKOV.py
    - ( ) ./cAndCwithStickyE/StickyE_MAIN.py
    - ( ) ./cAndCwithStickyE/StickyEtools.py
    - ( ) ./cAndCwithStickyE/StickyEparams.py
    - NOTE: assume that these have already been py3-ifyed under the most recent active fork ([link](https://github.com/llorracc/cAndCwithStickyE-Latest/))


