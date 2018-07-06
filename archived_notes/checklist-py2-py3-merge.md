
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
    - [x] ConsAggShockModel.py
        - [x] Run the "simplest" examples x2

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
    - [.] __init__.py

- [ ] ./HARK/HARK/ConsumptionSaving/ConsIndShockModelDemos/
    - [x] TryAlternativeParameterValues.py
    - [x] __init__.py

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
    - [x] cstwMPC.py
    - [x] SetupParamsCSTW.py
    - [?] MakeCSTWfigs.py
    - [?] MakeCSTWfigsForSlides.py
    - [x] __init__.py
    - [ ] cstwMPCold.py
    - [ ] SetupParamsCSTWold.py

- [ ] ./HARK/HARK/cAndCwithStickyE/
    - [x] StickyEmodel.py
    - [:] StickyE_NO_MARKOV.py
        - Note: this crashes my computer every time -- fills memory immediately.
    - [x] StickyE_MAIN.py
    - [x] StickyEtools.py
    - [x] StickyEparams.py
    - [x] __init__.py

- [ ] ./HARK/Testing/
    - [x] MultithreadDemo.py
    - [x] ModelTesting.py
        - unclear if working properly
    - [x] HARKutilities_UnitTests.py
    - [x] Comparison_UnitTests.py
    - [x] TractableBufferStockModel_UnitTests.py

- [ ] ./HARK/Documentation/conf.py
    - This not futurized because not part of HARK


