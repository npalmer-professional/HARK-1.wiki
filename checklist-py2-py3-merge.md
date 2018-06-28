
Process: for each executable .py file, meld-compare it to the original I did, and then run both in py2 and py3

steps for each executable file:

1. run "futurize" on newest file and output results
    - if major "old_div" suggestion made, **save where this is suggested**: filename and actual file contents suggested, in separate file, so can ask Matt about each of these for integer division. 
2. compare old vs new files in meld
    - also compare *this* to the futurize suggestions.
3. if exists, replace if __name__ == '__main__': with  def demo():
4. when things look fine, run new edited file in both py2 and py3:
    from HARK import whatever
    whatever.demo()  # if needed
5. After all is done, go remove all the ".bak" files created by futurize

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
    - [x] ConsIndShockModel.py
    - [ ] ConsAggShockModel.py
        - [x] Run the "simplest" examples x2
        - [ ] Run the full examples, which can take a while

- [ ] ./HARK/HARK/ConsumptionSaving/
    - [x] ConsMarkovModel.py
        - [ ] Note: need to create an issue formally when get all this done, about the missing thingy definition.
    - [x] TractableBufferStockModel.py
    - [x] ConsRepAgentModel.py
    - [x] ConsGenIncProcessModel.py
    - [x] RepAgentModel.py
    - [x] ConsPrefShockModel.py
    - [x] ConsumerParameters.py
    - [x] __init__.py
    - [x] ConsMedModel.py

        
- [ ] ./HARK/HARK/ConsumptionSaving/Demos/
    - [x] Fagereng_demo.py
    - [x] MPC_credit_vs_MPC_income.py
    - [x] Chinese_Growth.py
    - [x] NonDurables_During_Great_Recession.py
    - [x] __init__.py

- [ ] ./HARK/HARK/ConsumptionSaving/ConsIndShockModelDemos/
    - [x] Try-Alternative-Parameter-Values.py
    - [x] __init__.py


- [ ] NOTE: NEED TO RE-RUN ALL ITEMS ABOVE UNDER PY2 and PY3 to see if change required for HARK.core will affect anything!


- [x] ./HARK/HARK/FashionVictim/
    - [x] FashionVictimParams.py
    - [x] FashionVictimModel.py
    - [x] __init__.py

- [x] ./HARK/HARK/SolvingMicroDSOPs/
    - [x] SetupSCFdata.py
    - [x] EstimationParameters.py
    - [x] StructEstimation.py
    - [x] __init__.py

- [ ] ./HARK/HARK/cstwMPC/
    - [ ] cstwMPC.py
    - [ ] MakeCSTWfigs.py
    - [ ] SetupParamsCSTW.py
    - [ ] MakeCSTWfigsForSlides.py
    - [ ] __init__.py
    - [ ] cstwMPCold.py
    - [ ] SetupParamsCSTWold.py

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

- [ ] ./HARK/Documentation/conf.py








