Places Where Futurize Suggested old_div
=======================================

This is a list of the files, as well as the specific line-by-line suggestions, of where futurize suggested we use "old_div" to preserve the default integer-style division of Py2.7.x

Need to confirm with Matt if any of these require integer division. 

NOTE that I have not included integer division in any of these explicitly. I have added from __future__ import division to all of these, however, and we will need to go remove that from any of the file below that require explicit integer division. 


Summary list of files here:

- [ ] ./HARK/parallel.py
- [ ] interpolation.py
- [ ] ./HARK/ConsumptionSaving/ConsIndShockModel.py
- [ ] ./HARK/ConsumptionSaving/ConsAggShockModel.py

...and details for each file below:

Detailed File Notes from Futurize
=================================

--- ./HARK/ConsumptionSaving/ConsAggShockModel.py	(original)
+++ ./HARK/ConsumptionSaving/ConsAggShockModel.py	(refactored)
@@ -4,7 +4,13 @@
 basic solver.  Also includes a subclass of Market called CobbDouglas economy,
 used for solving "macroeconomic" models with aggregate shocks.
 '''
-
+from __future__ import division
+from __future__ import print_function
+from __future__ import absolute_import
+
+from builtins import str
+from builtins import range
+from past.utils import old_div
 import numpy as np
 import scipy.stats as stats
 from HARK.interpolation import LinearInterp, LinearInterpOnInterp1D, ConstantFunction, IdentityFunction,\
@@ -13,7 +19,7 @@
                            CRRAutility_invP, CRRAutility_inv, combineIndepDstns,\
                            approxMeanOneLognormal
 from HARK.simulation import drawDiscrete, drawUniform
-from ConsIndShockModel import ConsumerSolution, IndShockConsumerType
+from .ConsIndShockModel import ConsumerSolution, IndShockConsumerType
 from HARK import HARKobject, Market, AgentType
 from copy import deepcopy
 import matplotlib.pyplot as plt
@@ -99,7 +105,7 @@
         '''
         self.initializeSim()
         self.aLvlNow = self.kInit*np.ones(self.AgentCount) # Start simulation near SS
-        self.aNrmNow = self.aLvlNow/self.pLvlNow
+        self.aNrmNow = old_div(self.aLvlNow,self.pLvlNow)
 
     def updateSolutionTerminal(self):
         '''
@@ -230,7 +236,7 @@
         who_lives = np.logical_not(who_dies)
         wealth_living = np.sum(self.aLvlNow[who_lives])
         wealth_dead = np.sum(self.aLvlNow[who_dies])
-        Ractuarial = 1.0 + wealth_dead/wealth_living
+        Ractuarial = 1.0 + old_div(wealth_dead,wealth_living)
         self.aNrmNow[who_lives] = self.aNrmNow[who_lives]*Ractuarial
         self.aLvlNow[who_lives] = self.aLvlNow[who_lives]*Ractuarial
         return who_dies
@@ -586,10 +592,10 @@
 
     # Calculate returns to capital and labor in the next period
     AaggNow_tiled = np.tile(np.reshape(AFunc(Mgrid),(Mcount,1,1)),(1,aCount,ShkCount))
-    kNext_array = AaggNow_tiled/(PermGroFacAgg*PermShkAggValsNext_tiled) # Next period's aggregate capital to labor ratio
-    kNextEff_array = kNext_array/TranShkAggValsNext_tiled # Same thing, but account for *transitory* shock
+    kNext_array = old_div(AaggNow_tiled,(PermGroFacAgg*PermShkAggValsNext_tiled)) # Next period's aggregate capital to labor ratio
+    kNextEff_array = old_div(kNext_array,TranShkAggValsNext_tiled) # Same thing, but account for *transitory* shock
     R_array = Rfunc(kNextEff_array) # Interest factor on aggregate assets
-    Reff_array = R_array/LivPrb # Effective interest factor on individual assets *for survivors*
+    Reff_array = old_div(R_array,LivPrb) # Effective interest factor on individual assets *for survivors*
     wEff_array = wFunc(kNextEff_array)*TranShkAggValsNext_tiled # Effective wage rate (accounts for labor supply)
     PermShkTotal_array = PermGroFac*PermGroFacAgg*PermShkValsNext_tiled*PermShkAggValsNext_tiled # total / combined permanent shock
     Mnext_array = kNext_array*R_array + wEff_array # next period's aggregate market resources
@@ -614,7 +620,7 @@
     EndOfPrdvP = DiscFac*LivPrb*np.sum(vPnext_array*ShkPrbsNext_tiled,axis=2)
 
     # Calculate optimal consumption from each asset gridpoint
-    cNrmNow = EndOfPrdvP**(-1.0/CRRA)
+    cNrmNow = EndOfPrdvP**(old_div(-1.0,CRRA))
     mNrmNow = aNrmNow_tiled[:,:,0] + cNrmNow
 
     # Loop through the values in Mgrid and make a linear consumption function for each
@@ -757,10 +763,10 @@
         AaggNow_tiled = np.tile(np.reshape(AaggGrid,(Mcount,1,1)),(1,aCount,ShkCount))
 
         # Calculate returns to capital and labor in the next period
-        kNext_array = AaggNow_tiled/(PermGroFacAgg[j]*PermShkAggValsNext_tiled) # Next period's aggregate capital to labor ratio
-        kNextEff_array = kNext_array/TranShkAggValsNext_tiled # Same thing, but account for *transitory* shock
+        kNext_array = old_div(AaggNow_tiled,(PermGroFacAgg[j]*PermShkAggValsNext_tiled)) # Next period's aggregate capital to labor ratio
+        kNextEff_array = old_div(kNext_array,TranShkAggValsNext_tiled) # Same thing, but account for *transitory* shock
         R_array = Rfunc(kNextEff_array) # Interest factor on aggregate assets
-        Reff_array = R_array/LivPrb # Effective interest factor on individual assets *for survivors*
+        Reff_array = old_div(R_array,LivPrb) # Effective interest factor on individual assets *for survivors*
         wEff_array = wFunc(kNextEff_array)*TranShkAggValsNext_tiled # Effective wage rate (accounts for labor supply)
         PermShkTotal_array = PermGroFac*PermGroFacAgg[j]*PermShkValsNext_tiled*PermShkAggValsNext_tiled # total / combined permanent shock
         Mnext_array = kNext_array*R_array + wEff_array # next period's aggregate market resources
@@ -786,7 +792,7 @@
 
         # Make the conditional end-of-period marginal value function
         BoroCnstNat = LinearInterp(np.insert(AaggGrid,0,0.0),np.insert(BoroCnstNat_vec,0,0.0))
-        EndOfPrdvPnvrs = np.concatenate((np.zeros((Mcount,1)),EndOfPrdvP**(-1./CRRA)),axis=1)
+        EndOfPrdvPnvrs = np.concatenate((np.zeros((Mcount,1)),EndOfPrdvP**(old_div(-1.,CRRA))),axis=1)
         EndOfPrdvPnvrsFunc_base = BilinearInterp(np.transpose(EndOfPrdvPnvrs),np.insert(aXtraGrid,0,0.0),AaggGrid)
         EndOfPrdvPnvrsFunc = VariableLowerBoundFunc2D(EndOfPrdvPnvrsFunc_base,BoroCnstNat)
         EndOfPrdvPfunc_cond.append(MargValueFunc2D(EndOfPrdvPnvrsFunc,CRRA))
@@ -825,7 +831,7 @@
                 EndOfPrdvP += MrkvArray[i,j]*temp
 
         # Calculate consumption and the endogenous mNrm gridpoints for this state
-        cNrmNow = EndOfPrdvP**(-1./CRRA)
+        cNrmNow = EndOfPrdvP**(old_div(-1.,CRRA))
         mNrmNow = aNrmNow_tiled + cNrmNow
 
         # Loop through the values in Mgrid and make a piecewise linear consumption function for each
@@ -934,12 +940,12 @@
         -------
         None
         '''
-        self.kSS    = ((self.getPermGroFacAggLR()**(self.CRRA)/self.DiscFac - (1.0-self.DeprFac))/self.CapShare)**(1.0/(self.CapShare-1.0))
+        self.kSS    = (old_div((old_div(self.getPermGroFacAggLR()**(self.CRRA),self.DiscFac) - (1.0-self.DeprFac)),self.CapShare))**(old_div(1.0,(self.CapShare-1.0)))
         self.KtoYSS = self.kSS**(1.0-self.CapShare)
         self.wRteSS = (1.0-self.CapShare)*self.kSS**(self.CapShare)
         self.RfreeSS = (1.0 + self.CapShare*self.kSS**(self.CapShare-1.0) - self.DeprFac)
         self.MSS = self.kSS*self.RfreeSS + self.wRteSS
-        self.convertKtoY = lambda KtoY : KtoY**(1.0/(1.0 - self.CapShare)) # converts K/Y to K/L
+        self.convertKtoY = lambda KtoY : KtoY**(old_div(1.0,(1.0 - self.CapShare))) # converts K/Y to K/L
         self.Rfunc = lambda k : (1.0 + self.CapShare*k**(self.CapShare-1.0) - self.DeprFac)
         self.wFunc = lambda k : ((1.0-self.CapShare)*k**(self.CapShare))
         self.KtoLnow_init = self.kSS
@@ -1047,7 +1053,7 @@
             aggregate permanent and transitory shocks.
         '''
         # Calculate aggregate savings
-        AaggPrev = np.mean(np.array(aLvlNow))/np.mean(pLvlNow) # End-of-period savings from last period
+        AaggPrev = old_div(np.mean(np.array(aLvlNow)),np.mean(pLvlNow)) # End-of-period savings from last period
         # Calculate aggregate capital this period
         AggregateK = np.mean(np.array(aLvlNow)) # ...becomes capital today
         # This version uses end-of-period assets and
@@ -1063,10 +1069,10 @@
         AggregateL = np.mean(pLvlNow)*PermShkAggNow
 
         # Calculate the interest factor and wage rate this period
-        KtoLnow = AggregateK/AggregateL
+        KtoLnow = old_div(AggregateK,AggregateL)
         self.KtoYnow = KtoLnow**(1.0-self.CapShare)
-        RfreeNow = self.Rfunc(KtoLnow/TranShkAggNow)
-        wRteNow  = self.wFunc(KtoLnow/TranShkAggNow)
+        RfreeNow = self.Rfunc(old_div(KtoLnow,TranShkAggNow))
+        wRteNow  = self.wFunc(old_div(KtoLnow,TranShkAggNow))
         MaggNow  = KtoLnow*RfreeNow + wRteNow*TranShkAggNow
         self.KtoLnow = KtoLnow   # Need to store this as it is a sow variable
 
@@ -1278,13 +1284,13 @@
         self.Shk_idx += 1
 
         # Factor prices are constant
-        RfreeNow = self.Rfunc(1.0/PermShkAggNow)
-        wRteNow  = self.wFunc(1.0/PermShkAggNow)
+        RfreeNow = self.Rfunc(old_div(1.0,PermShkAggNow))
+        wRteNow  = self.wFunc(old_div(1.0,PermShkAggNow))
 
         # Aggregates are irrelavent
         AaggNow = 1.0
         MaggNow = 1.0
-        KtoLnow = 1.0/PermShkAggNow
+        KtoLnow = old_div(1.0,PermShkAggNow)
 
         # Package the results into an object and return it
         AggVarsNow = CobbDouglasAggVars(MaggNow,AaggNow,KtoLnow,RfreeNow,wRteNow,PermShkAggNow,TranShkAggNow)
@@ -1367,7 +1373,7 @@
         w, v = np.linalg.eig(np.transpose(self.MrkvArray))
         idx = (np.abs(w-1.0)).argmin()
         x = v[:,idx].astype(float)
-        LR_dstn = (x/np.sum(x))
+        LR_dstn = (old_div(x,np.sum(x)))
 
         # Return the weighted average of aggregate permanent income growth factors
         PermGroFacAggLR = np.dot(LR_dstn,np.array(self.PermGroFacAgg))
@@ -1483,7 +1489,7 @@
         w, v = np.linalg.eig(np.transpose(self.MrkvArray))
         idx = (np.abs(w-1.0)).argmin()
         x = v[:,idx].astype(float)
-        LR_dstn = (x/np.sum(x))
+        LR_dstn = (old_div(x,np.sum(x)))
 
         # Initialize the Markov history and set up transitions
         MrkvNow_hist = np.zeros(self.act_T_orig,dtype=int)
@@ -1517,12 +1523,12 @@
                 never_visited = np.where(np.array(state_T == 0))[0]
                 MrkvNow = np.random.choice(never_visited)
             else: # Otherwise, use logit choice probabilities to visit an underrepresented state
-                emp_dstn   = state_T/act_T
-                ratios     = LR_dstn/emp_dstn
+                emp_dstn   = old_div(state_T,act_T)
+                ratios     = old_div(LR_dstn,emp_dstn)
                 ratios_adj = ratios - np.max(ratios)
-                ratios_exp = np.exp(ratios_adj/logit_scale)
+                ratios_exp = np.exp(old_div(ratios_adj,logit_scale))
                 ratios_sum = np.sum(ratios_exp)
-                jump_probs = ratios_exp/ratios_sum
+                jump_probs = old_div(ratios_exp,ratios_sum)
                 cum_probs  = np.cumsum(jump_probs)
                 MrkvNow    = np.searchsorted(cum_probs,draws[-1])
 
@@ -1750,7 +1756,7 @@
 ###############################################################################
 
 def demo():
-    import ConsumerParameters as Params
+    from . import ConsumerParameters as Params
     from time import clock
     from HARK.utilities import plotFuncs
     mystr = lambda number : "{:.4f}".format(number)
@@ -1864,8 +1870,8 @@
         # Make a Krusell-Smith agent type
         # NOTE: These agents aren't exactly like KS, as they don't have serially correlated unemployment
         KSexampleType = deepcopy(AggShockMrkvExample)
-        KSexampleType.IncomeDstn[0] = [[np.array([0.96,0.04]),np.array([1.0,1.0]),np.array([1.0/0.96,0.0])],
-                                      [np.array([0.90,0.10]),np.array([1.0,1.0]),np.array([1.0/0.90,0.0])]]
+        KSexampleType.IncomeDstn[0] = [[np.array([0.96,0.04]),np.array([1.0,1.0]),np.array([old_div(1.0,0.96),0.0])],
+                                      [np.array([0.90,0.10]),np.array([1.0,1.0]),np.array([old_div(1.0,0.90),0.0])]]
 
         # Make a KS economy
         KSeconomy = deepcopy(MrkvEconomyExample)


--- ./HARK/ConsumptionSaving/ConsIndShockModel.py	(original)
+++ ./HARK/ConsumptionSaving/ConsIndShockModel.py	(refactored)
@@ -12,7 +12,14 @@
 See NARK for information on variable naming conventions.
 See HARK documentation for mathematical descriptions of the models being solved.
 '''
-
+from __future__ import division
+from __future__ import print_function
+from __future__ import absolute_import
+
+from builtins import str
+from builtins import range
+from builtins import object
+from past.utils import old_div
 from copy import copy, deepcopy
 import numpy as np
 from scipy.optimize import newton
@@ -403,7 +410,7 @@
         -------
         none
         '''
-        MPCnvrs      = self.MPC**(-self.CRRA/(1.0-self.CRRA))
+        MPCnvrs      = self.MPC**(old_div(-self.CRRA,(1.0-self.CRRA)))
         vFuncNvrs    = LinearInterp(np.array([self.mNrmMin, self.mNrmMin+1.0]),np.array([0.0, MPCnvrs]))
         self.vFunc   = ValueFunc(vFuncNvrs,self.CRRA)
         self.vPfunc  = MargValueFunc(self.cFunc,self.CRRA)
@@ -421,11 +428,11 @@
         none
         '''
         # Calculate human wealth this period (and lower bound of m)
-        self.hNrmNow = (self.PermGroFac/self.Rfree)*(self.solution_next.hNrm + 1.0)
+        self.hNrmNow = (old_div(self.PermGroFac,self.Rfree))*(self.solution_next.hNrm + 1.0)
         self.mNrmMin = -self.hNrmNow
         # Calculate the (constant) marginal propensity to consume
-        PatFac       = ((self.Rfree*self.DiscFacEff)**(1.0/self.CRRA))/self.Rfree
-        self.MPC     = 1.0/(1.0 + PatFac/self.solution_next.MPCmin)
+        PatFac       = old_div(((self.Rfree*self.DiscFacEff)**(old_div(1.0,self.CRRA))),self.Rfree)
+        self.MPC     = old_div(1.0,(1.0 + old_div(PatFac,self.solution_next.MPCmin)))
         # Construct the consumption function
         self.cFunc   = LinearInterp([self.mNrmMin, self.mNrmMin+1.0],[0.0, self.MPC])
         # Add two attributes to enable calculation of steady state market resources
@@ -449,7 +456,7 @@
             Same solution that was passed, but now with the attribute mNrmSS.
         '''
         # Make a linear function of all combinations of c and m that yield mNext = mNow
-        mZeroChangeFunc = lambda m : (1.0-self.PermGroFac/self.Rfree)*m + (self.PermGroFac/self.Rfree)*self.ExIncNext
+        mZeroChangeFunc = lambda m : (1.0-old_div(self.PermGroFac,self.Rfree))*m + (old_div(self.PermGroFac,self.Rfree))*self.ExIncNext
 
         # Find the steady state level of market resources
         searchSSfunc = lambda m : solution.cFunc(m) - mZeroChangeFunc(m) # A zero of this is SS market resources
@@ -694,12 +701,12 @@
             self.vFuncNext    = solution_next.vFunc
 
         # Update the bounding MPCs and PDV of human wealth:
-        self.PatFac       = ((self.Rfree*self.DiscFacEff)**(1.0/self.CRRA))/self.Rfree
-        self.MPCminNow    = 1.0/(1.0 + self.PatFac/solution_next.MPCmin)
+        self.PatFac       = old_div(((self.Rfree*self.DiscFacEff)**(old_div(1.0,self.CRRA))),self.Rfree)
+        self.MPCminNow    = old_div(1.0,(1.0 + old_div(self.PatFac,solution_next.MPCmin)))
         self.ExIncNext    = np.dot(self.ShkPrbsNext,self.TranShkValsNext*self.PermShkValsNext)
         self.hNrmNow      = self.PermGroFac/self.Rfree*(self.ExIncNext + solution_next.hNrm)
-        self.MPCmaxNow    = 1.0/(1.0 + (self.WorstIncPrb**(1.0/self.CRRA))*
-                                        self.PatFac/solution_next.MPCmax)
+        self.MPCmaxNow    = old_div(1.0,(1.0 + (self.WorstIncPrb**(old_div(1.0,self.CRRA)))*
+                                        self.PatFac/solution_next.MPCmax))
 
 
     def defBoroCnst(self,BoroCnstArt):
@@ -1005,8 +1012,8 @@
         EndOfPrdvPP = self.DiscFacEff*self.Rfree*self.Rfree*self.PermGroFac**(-self.CRRA-1.0)* \
                       np.sum(self.PermShkVals_temp**(-self.CRRA-1.0)*
                              self.vPPfuncNext(self.mNrmNext)*self.ShkPrbs_temp,axis=0)
-        dcda        = EndOfPrdvPP/self.uPP(np.array(cNrm[1:]))
-        MPC         = dcda/(dcda+1.)
+        dcda        = old_div(EndOfPrdvPP,self.uPP(np.array(cNrm[1:])))
+        MPC         = old_div(dcda,(dcda+1.))
         MPC         = np.insert(MPC,0,self.MPCmaxNow)
 
         cFuncNowUnc = CubicInterp(mNrm,cNrm,MPC,self.MPCminNow*self.hNrmNow,self.MPCminNow)
@@ -1093,8 +1100,8 @@
         vNvrsP       = vPnow*self.uinvP(vNrmNow)
         mNrm_temp    = np.insert(mNrm_temp,0,self.mNrmMinNow)
         vNvrs        = np.insert(vNvrs,0,0.0)
-        vNvrsP       = np.insert(vNvrsP,0,self.MPCmaxEff**(-self.CRRA/(1.0-self.CRRA)))
-        MPCminNvrs   = self.MPCminNow**(-self.CRRA/(1.0-self.CRRA))
+        vNvrsP       = np.insert(vNvrsP,0,self.MPCmaxEff**(old_div(-self.CRRA,(1.0-self.CRRA))))
+        MPCminNvrs   = self.MPCminNow**(old_div(-self.CRRA,(1.0-self.CRRA)))
         vNvrsFuncNow = CubicInterp(mNrm_temp,vNvrs,vNvrsP,MPCminNvrs*self.hNrmNow,MPCminNvrs)
         vFuncNow     = ValueFunc(vNvrsFuncNow,self.CRRA)
         return vFuncNow
@@ -1348,8 +1355,8 @@
         # Recalculate the minimum MPC and human wealth using the interest factor on saving.
         # This overwrites values from setAndUpdateValues, which were based on Rboro instead.
         if KinkBool:
-            PatFacTop         = ((self.Rsave*self.DiscFacEff)**(1.0/self.CRRA))/self.Rsave
-            self.MPCminNow    = 1.0/(1.0 + PatFacTop/self.solution_next.MPCmin)
+            PatFacTop         = old_div(((self.Rsave*self.DiscFacEff)**(old_div(1.0,self.CRRA))),self.Rsave)
+            self.MPCminNow    = old_div(1.0,(1.0 + old_div(PatFacTop,self.solution_next.MPCmin)))
             self.hNrmNow      = self.PermGroFac/self.Rsave*(np.dot(self.ShkPrbsNext,
                                 self.TranShkValsNext*self.PermShkValsNext) + self.solution_next.hNrm)
 
@@ -1623,7 +1630,7 @@
         # Calculate new states: normalized market resources and permanent income level
         self.pLvlNow = pLvlPrev*self.PermShkNow # Updated permanent income level
         self.PlvlAggNow = self.PlvlAggNow*self.PermShkAggNow # Updated aggregate permanent productivity level
-        ReffNow      = RfreeNow/self.PermShkNow # "Effective" interest factor on normalized assets
+        ReffNow      = old_div(RfreeNow,self.PermShkNow) # "Effective" interest factor on normalized assets
         self.bNrmNow = ReffNow*aNrmPrev         # Bank balances before labor income
         self.mNrmNow = self.bNrmNow + self.TranShkNow # Market resources after income
         return None
@@ -1691,31 +1698,31 @@
             return
 
         #Evaluate and report on the return impatience condition
-        RIC=(self.LivPrb[0]*(self.Rfree*self.DiscFac)**(1/self.CRRA))/self.Rfree
+        RIC=old_div((self.LivPrb[0]*(self.Rfree*self.DiscFac)**(old_div(1,self.CRRA))),self.Rfree)
         if RIC<1:
-            print 'The return impatiance factor value for the supplied parameter values satisfies the return impatiance condition.'
+            print('The return impatiance factor value for the supplied parameter values satisfies the return impatiance condition.')
         else:
-            print 'The given type violates the return impatience condition with the supplied parameter values. Therefore, a nondegenerate solution may not be available. See Table 3 in "Theoretical Foundations of Buffer Stock Saving" (Carroll, 2011) to check which conditions are sufficient for a nondegenerate solution.'
+            print('The given type violates the return impatience condition with the supplied parameter values. Therefore, a nondegenerate solution may not be available. See Table 3 in "Theoretical Foundations of Buffer Stock Saving" (Carroll, 2011) to check which conditions are sufficient for a nondegenerate solution.')
         if verbose:
-            print 'The return impatiance factor value for the supplied parameter values is ' + str(RIC)
+            print('The return impatiance factor value for the supplied parameter values is ' + str(RIC))
 
         #Evaluate and report on the absolute impatience condition
-        AIC=self.LivPrb[0]*(self.Rfree*self.DiscFac)**(1/self.CRRA)
+        AIC=self.LivPrb[0]*(self.Rfree*self.DiscFac)**(old_div(1,self.CRRA))
         if AIC<1:
-            print 'The absolute impatiance factor value for the supplied parameter values satisfies the absolute impatiance condition.'
+            print('The absolute impatiance factor value for the supplied parameter values satisfies the absolute impatiance condition.')
         else:
-            print 'The given type violates the absolute impatience condition with the supplied parameter values. Therefore, a nondegenerate solution may not be available. See Table 3 in "Theoretical Foundations of Buffer Stock Saving" (Carroll, 2011) to check which conditions are sufficient for a nondegenerate solution.'
+            print('The given type violates the absolute impatience condition with the supplied parameter values. Therefore, a nondegenerate solution may not be available. See Table 3 in "Theoretical Foundations of Buffer Stock Saving" (Carroll, 2011) to check which conditions are sufficient for a nondegenerate solution.')
         if verbose:
-            print 'The absolute impatiance factor value for the supplied parameter values is ' + str(AIC)
+            print('The absolute impatiance factor value for the supplied parameter values is ' + str(AIC))
 
         #Evaluate and report on the finite human wealth condition
-        FHWC=self.PermGroFac[0]/self.Rfree
+        FHWC=old_div(self.PermGroFac[0],self.Rfree)
         if FHWC<1:
-            print 'The finite human wealth factor value for the supplied parameter values satisfies the finite human wealth condition.'
+            print('The finite human wealth factor value for the supplied parameter values satisfies the finite human wealth condition.')
         else:
-            print 'The given type violates the finite human wealth condition with the supplied parameter values. Therefore, a nondegenerate solution may not be available. See Table 3 in "Theoretical Foundations of Buffer Stock Saving" (Carroll, 2011) to check which conditions are sufficient for a nondegenerate solution.'
+            print('The given type violates the finite human wealth condition with the supplied parameter values. Therefore, a nondegenerate solution may not be available. See Table 3 in "Theoretical Foundations of Buffer Stock Saving" (Carroll, 2011) to check which conditions are sufficient for a nondegenerate solution.')
         if verbose:
-            print 'The finite human wealth factor value for the supplied parameter values is ' + str(FHWC)
+            print('The finite human wealth factor value for the supplied parameter values is ' + str(FHWC))
 
 
 class IndShockConsumerType(PerfForesightConsumerType):
@@ -1888,15 +1895,15 @@
         WorstIncPrb       = np.sum(ShkPrbsNext[(PermShkValsNext*TranShkValsNext)==WorstIncNext])
 
         # Calculate human wealth and the infinite horizon natural borrowing constraint
-        hNrm              = (ExIncNext*self.PermGroFac[0]/self.Rfree)/(1.0-self.PermGroFac[0]/self.Rfree)
+        hNrm              = old_div((ExIncNext*self.PermGroFac[0]/self.Rfree),(1.0-old_div(self.PermGroFac[0],self.Rfree)))
         temp              = self.PermGroFac[0]*PermShkMinNext/self.Rfree
         BoroCnstNat       = -TranShkMinNext*temp/(1.0-temp)
 
-        PatFac    = (self.DiscFac*self.LivPrb[0]*self.Rfree)**(1.0/self.CRRA)/self.Rfree
+        PatFac    = old_div((self.DiscFac*self.LivPrb[0]*self.Rfree)**(old_div(1.0,self.CRRA)),self.Rfree)
         if BoroCnstNat < self.BoroCnstArt:
             MPCmax    = 1.0 # if natural borrowing constraint is overridden by artificial one, MPCmax is 1
         else:
-            MPCmax    = 1.0 - WorstIncPrb**(1.0/self.CRRA)*PatFac
+            MPCmax    = 1.0 - WorstIncPrb**(old_div(1.0,self.CRRA))*PatFac
         MPCmin = 1.0 - PatFac
 
         # Store the results as attributes of self
@@ -1969,10 +1976,10 @@
         # Calculate expected marginal value and implied optimal consumption
         ExvPnextGrid = self.DiscFac*self.Rfree*self.LivPrb[0]*self.PermGroFac[0]**(-self.CRRA)* \
                        np.sum(PermShkVals_tiled**(-self.CRRA)*vPnextArray*ShkPrbs_tiled,axis=0)
-        cOptGrid     = ExvPnextGrid**(-1.0/self.CRRA)
+        cOptGrid     = ExvPnextGrid**(old_div(-1.0,self.CRRA))
 
         # Calculate Euler error and store an interpolated function
-        EulerErrorNrmGrid = (cNowGrid - cOptGrid)/cOptGrid
+        EulerErrorNrmGrid = old_div((cNowGrid - cOptGrid),cOptGrid)
         eulerErrorFunc    = LinearInterp(mNowGrid,EulerErrorNrmGrid)
         self.eulerErrorFunc = eulerErrorFunc
 
@@ -2012,38 +2019,38 @@
 
         #Get expected psi inverse
         for i in range(len(self.PermShkDstn[1])):
-            exp_psi_inv=exp_psi_inv+(1.0/self.PermShkCount)*(self.PermShkDstn[1][i])**(-1)
+            exp_psi_inv=exp_psi_inv+(old_div(1.0,self.PermShkCount))*(self.PermShkDstn[1][i])**(-1)
 
         #Get expected psi to the power one minus CRRA
         for i in range(len(self.PermShkDstn[1])):
-            exp_psi_to_one_minus_rho=exp_psi_to_one_minus_rho+(1.0/self.PermShkCount)*(self.PermShkDstn[1][i])**(1-self.CRRA)
+            exp_psi_to_one_minus_rho=exp_psi_to_one_minus_rho+(old_div(1.0,self.PermShkCount))*(self.PermShkDstn[1][i])**(1-self.CRRA)
 
         #Evaluate and report on the growth impatience condition
-        GIC=(self.LivPrb[0]*exp_psi_inv*(self.Rfree*self.DiscFac)**(1/self.CRRA))/self.PermGroFac[0]
+        GIC=old_div((self.LivPrb[0]*exp_psi_inv*(self.Rfree*self.DiscFac)**(old_div(1,self.CRRA))),self.PermGroFac[0])
         if GIC<1:
-            print 'The growth impatiance factor value for the supplied parameter values satisfies the growth impatiance condition.'
+            print('The growth impatiance factor value for the supplied parameter values satisfies the growth impatiance condition.')
         else:
-            print 'The given type violates the growth impatience condition with the supplied parameter values. Therefore, a nondegenerate solution may not be available. See Table 3 in "Theoretical Foundations of Buffer Stock Saving" (Carroll, 2011) to check which conditions are sufficient for a nondegenerate solution.'
+            print('The given type violates the growth impatience condition with the supplied parameter values. Therefore, a nondegenerate solution may not be available. See Table 3 in "Theoretical Foundations of Buffer Stock Saving" (Carroll, 2011) to check which conditions are sufficient for a nondegenerate solution.')
         if verbose:
-            print 'The growth impatiance factor value for the supplied parameter values is ' + str(GIC)
+            print('The growth impatiance factor value for the supplied parameter values is ' + str(GIC))
 
         #Evaluate and report on the weak return impatience condition
-        WRIC=(self.LivPrb[0]*(self.UnempPrb**(1/self.CRRA))*(self.Rfree*self.DiscFac)**(1/self.CRRA))/self.Rfree
+        WRIC=old_div((self.LivPrb[0]*(self.UnempPrb**(old_div(1,self.CRRA)))*(self.Rfree*self.DiscFac)**(old_div(1,self.CRRA))),self.Rfree)
         if WRIC<1:
-            print 'The weak return impatiance factor value for the supplied parameter values satisfies the weak return impatiance condition.'
+            print('The weak return impatiance factor value for the supplied parameter values satisfies the weak return impatiance condition.')
         else:
-            print 'The given type violates the weak return impatience condition with the supplied parameter values. Therefore, a nondegenerate solution may not be available. See Table 3 in "Theoretical Foundations of Buffer Stock Saving" (Carroll, 2011) to check which conditions are sufficient for a nondegenerate solution.'
+            print('The given type violates the weak return impatience condition with the supplied parameter values. Therefore, a nondegenerate solution may not be available. See Table 3 in "Theoretical Foundations of Buffer Stock Saving" (Carroll, 2011) to check which conditions are sufficient for a nondegenerate solution.')
         if verbose:
-            print 'The weak return impatiance factor value for the supplied parameter values is ' + str(WRIC)
+            print('The weak return impatiance factor value for the supplied parameter values is ' + str(WRIC))
 
         #Evaluate and report on the finite value of autarky condition
         FVAC=self.LivPrb[0]*self.DiscFac*exp_psi_to_one_minus_rho*(self.PermGroFac[0]**(1-self.CRRA))
         if FVAC<1:
-            print 'The finite value of autarky factor value for the supplied parameter values satisfies the finite value of autarky condition.'
+            print('The finite value of autarky factor value for the supplied parameter values satisfies the finite value of autarky condition.')
         else:
-            print 'The given type violates the finite value of autarky condition with the supplied parameter values. Therefore, a nondegenerate solution may not be available. See Table 3 in "Theoretical Foundations of Buffer Stock Saving" (Carroll, 2011) to check which conditions are sufficient for a nondegenerate solution.'
+            print('The given type violates the finite value of autarky condition with the supplied parameter values. Therefore, a nondegenerate solution may not be available. See Table 3 in "Theoretical Foundations of Buffer Stock Saving" (Carroll, 2011) to check which conditions are sufficient for a nondegenerate solution.')
         if verbose:
-            print 'The finite value of autarky factor value for the supplied parameter values is ' + str(FVAC)
+            print('The finite value of autarky factor value for the supplied parameter values is ' + str(FVAC))
 
 class KinkedRconsumerType(IndShockConsumerType):
     '''
@@ -2109,16 +2116,16 @@
         WorstIncPrb       = np.sum(ShkPrbsNext[(PermShkValsNext*TranShkValsNext)==WorstIncNext])
 
         # Calculate human wealth and the infinite horizon natural borrowing constraint
-        hNrm              = (ExIncNext*self.PermGroFac[0]/self.Rsave)/(1.0-self.PermGroFac[0]/self.Rsave)
+        hNrm              = old_div((ExIncNext*self.PermGroFac[0]/self.Rsave),(1.0-old_div(self.PermGroFac[0],self.Rsave)))
         temp              = self.PermGroFac[0]*PermShkMinNext/self.Rboro
         BoroCnstNat       = -TranShkMinNext*temp/(1.0-temp)
 
-        PatFacTop = (self.DiscFac*self.LivPrb[0]*self.Rsave)**(1.0/self.CRRA)/self.Rsave
-        PatFacBot = (self.DiscFac*self.LivPrb[0]*self.Rboro)**(1.0/self.CRRA)/self.Rboro
+        PatFacTop = old_div((self.DiscFac*self.LivPrb[0]*self.Rsave)**(old_div(1.0,self.CRRA)),self.Rsave)
+        PatFacBot = old_div((self.DiscFac*self.LivPrb[0]*self.Rboro)**(old_div(1.0,self.CRRA)),self.Rboro)
         if BoroCnstNat < self.BoroCnstArt:
             MPCmax    = 1.0 # if natural borrowing constraint is overridden by artificial one, MPCmax is 1
         else:
-            MPCmax    = 1.0 - WorstIncPrb**(1.0/self.CRRA)*PatFacBot
+            MPCmax    = 1.0 - WorstIncPrb**(old_div(1.0,self.CRRA))*PatFacBot
         MPCmin = 1.0 - PatFacTop
 
         # Store the results as attributes of self
@@ -2277,7 +2284,7 @@
         if UnempPrbRet > 0:
             PermShkValsRet  = np.array([1.0, 1.0])    # Permanent income is deterministic in retirement (2 states for temp income shocks)
             TranShkValsRet  = np.array([IncUnempRet,
-                                        (1.0-UnempPrbRet*IncUnempRet)/(1.0-UnempPrbRet)])
+                                        old_div((1.0-UnempPrbRet*IncUnempRet),(1.0-UnempPrbRet))])
             ShkPrbsRet      = np.array([UnempPrbRet, 1.0-UnempPrbRet])
         else:
             PermShkValsRet  = np.array([1.0])
@@ -2382,8 +2389,8 @@
     elif grid_type == "exp_mult":
         aXtraGrid = makeGridExpMult(ming=aXtraMin, maxg=aXtraMax, ng=aXtraCount, timestonest=exp_nest)
     else:
-        raise Exception, "grid_type not recognized in __init__." + \
-                         "Please ensure grid_type is 'linear' or 'exp_mult'"
+        raise Exception("grid_type not recognized in __init__." + \
+                         "Please ensure grid_type is 'linear' or 'exp_mult'")
 
     # Add in additional points for the grid:
     for a in aXtraExtra:
@@ -2397,7 +2404,7 @@
 ####################################################################################################
 
 if __name__ == '__main__':
-    import ConsumerParameters as Params
+    from . import ConsumerParameters as Params
     from HARK.utilities import plotFuncsDer, plotFuncs
     from time import clock
     mystr = lambda number : "{:.4f}".format(number)






--- ./HARK/parallel.py	(original)
+++ ./HARK/parallel.py	(refactored)
@@ -3,6 +3,12 @@
 and joblib.  Packages can be installed by typing "conda install dill" (etc) at
 a command prompt.
 '''
+from __future__ import division
+from __future__ import print_function
+from builtins import zip
+from builtins import str
+from builtins import range
+from past.utils import old_div
 import multiprocessing
 import numpy as np
 from time import clock
@@ -18,9 +24,9 @@
     # such that they will raise useful errors if called.
     def raiseImportError(moduleStr):
         def defineImportError(*args, **kwargs):
-            raise ImportError,moduleStr + ' could not be imported, and is required for this'+\
+            raise ImportError(moduleStr + ' could not be imported, and is required for this'+\
             ' function.  See HARK documentation for more information on how to install the ' \
-            + moduleStr + ' module.'
+            + moduleStr + ' module.')
         return defineImportError
 
     Parallel = raiseImportError('joblib')
@@ -227,7 +233,7 @@
             print('Resuming search after ' + str(iters) + ' iterations and ' + str(evals) + ' function evaluations.')
 
     # Initialize some inputs for the multithreader
-    j_list = range(N-P,N)
+    j_list = list(range(N-P,N))
     opt_params= [r_param,c_param,e_param]
 
     # Run the Nelder-Mead algorithm until a terminal condition is met
@@ -360,15 +366,15 @@
     '''
     f = open(name + '.txt','rb')
     my_reader = csv.reader(f,delimiter=' ')
-    my_shape_txt = my_reader.next()
+    my_shape_txt = next(my_reader)
     shape0 = int(my_shape_txt[0])
     shape1 = int(my_shape_txt[1])
-    my_nums_txt = my_reader.next()
+    my_nums_txt = next(my_reader)
     iters = int(my_nums_txt[0])
     evals = int(my_nums_txt[1])
-    simplex_flat = np.array(my_reader.next(),dtype=float)
+    simplex_flat = np.array(next(my_reader),dtype=float)
     simplex = np.reshape(simplex_flat,(shape0,shape1))
-    fvals = np.array(my_reader.next(),dtype=float)
+    fvals = np.array(next(my_reader),dtype=float)
     f.close()
 
     return simplex, fvals, iters, evals
@@ -475,7 +481,7 @@
     P = 24
     my_guess = np.random.rand(K) - 0.5
     def testFunc1(x):
-        return np.sum(x**2.0)/x.size
+        return old_div(np.sum(x**2.0),x.size)
 
     xopt, fmin = parallelNelderMead(testFunc1,my_guess,P=P,maxiter=300,savefreq=100,name='testfile',resume=False)
     xopt2, fmin2 = parallelNelderMead(testFunc1,xopt,P=P)




interpolation.py
-----------------

--- ./HARK/interpolation.py	(original)
+++ ./HARK/interpolation.py	(refactored)
@@ -6,9 +6,14 @@
 convergence.  The interpolator classes currently in this module inherit their
 distance method from HARKobject.
 '''
-
+from __future__ import division
+from __future__ import print_function
+from __future__ import absolute_import
+
+from builtins import range
+from past.utils import old_div
 import numpy as np
-from core import HARKobject
+from .core import HARKobject
 from copy import deepcopy
 
 def _isscalar(x):
@@ -734,12 +739,12 @@
 
         # Make a decay extrapolation
         if intercept_limit is not None and slope_limit is not None:
-            slope_at_top = (y_list[-1] - y_list[-2])/(x_list[-1] - x_list[-2])
+            slope_at_top = old_div((y_list[-1] - y_list[-2]),(x_list[-1] - x_list[-2]))
             level_diff   = intercept_limit + slope_limit*x_list[-1] - y_list[-1]
             slope_diff   = slope_limit - slope_at_top
 
             self.decay_extrap_A  = level_diff
-            self.decay_extrap_B  = -slope_diff/level_diff
+            self.decay_extrap_B  = old_div(-slope_diff,level_diff)
             self.intercept_limit = intercept_limit
             self.slope_limit     = slope_limit
             self.decay_extrap    = True
@@ -769,12 +774,12 @@
 
 
         i      = np.maximum(np.searchsorted(self.x_list[:-1],x),1)
-        alpha  = (x-self.x_list[i-1])/(self.x_list[i]-self.x_list[i-1])
+        alpha  = old_div((x-self.x_list[i-1]),(self.x_list[i]-self.x_list[i-1]))
 
         if _eval:
                 y = (1.-alpha)*self.y_list[i-1] + alpha*self.y_list[i]
         if _Der:
-                dydx = (self.y_list[i] - self.y_list[i-1])/(self.x_list[i] - self.x_list[i-1])
+                dydx = old_div((self.y_list[i] - self.y_list[i-1]),(self.x_list[i] - self.x_list[i-1]))
 
         if not self.lower_extrap:
             below_lower_bound = x < self.x_list[0]
@@ -880,7 +885,7 @@
             self.coeffs = [[np.nan,np.nan,np.nan,np.nan]]
 
         # Calculate interpolation coefficients on segments mapped to [0,1]
-        for i in xrange(self.n-1):
+        for i in range(self.n-1):
            x0 = x_list[i]
            y0 = y_list[i]
            x1 = x_list[i+1]
@@ -899,7 +904,7 @@
         gap = slope_limit*x1 + intercept_limit - y1
         slope = slope_limit - dydx_list[self.n-1]
         if (gap != 0) and (slope <= 0):
-            temp = [intercept_limit, slope_limit, gap, slope/gap]
+            temp = [intercept_limit, slope_limit, gap, old_div(slope,gap)]
         elif slope > 0:
             temp = [intercept_limit, slope_limit, 0, 0] # fixing a problem when slope is positive
         else:
@@ -917,7 +922,7 @@
             if pos == 0:
                 y = self.coeffs[0,0] + self.coeffs[0,1]*(x - self.x_list[0])
             elif (pos < self.n):
-                alpha = (x - self.x_list[pos-1])/(self.x_list[pos] - self.x_list[pos-1])
+                alpha = old_div((x - self.x_list[pos-1]),(self.x_list[pos] - self.x_list[pos-1]))
                 y = self.coeffs[pos,0] + alpha*(self.coeffs[pos,1] + alpha*(self.coeffs[pos,2] + alpha*self.coeffs[pos,3]))
             else:
                 alpha = x - self.x_list[self.n-1]
@@ -934,7 +939,7 @@
                 # Do the "in bounds" evaluation points
                 i = pos[in_bnds]
                 coeffs_in = self.coeffs[i,:]
-                alpha = (x[in_bnds] - self.x_list[i-1])/(self.x_list[i] - self.x_list[i-1])
+                alpha = old_div((x[in_bnds] - self.x_list[i-1]),(self.x_list[i] - self.x_list[i-1]))
                 y[in_bnds] = coeffs_in[:,0] + alpha*(coeffs_in[:,1] + alpha*(coeffs_in[:,2] + alpha*coeffs_in[:,3]))
 
                 # Do the "out of bounds" evaluation points
@@ -953,8 +958,8 @@
             if pos == 0:
                 dydx = self.coeffs[0,1]
             elif (pos < self.n):
-                alpha = (x - self.x_list[pos-1])/(self.x_list[pos] - self.x_list[pos-1])
-                dydx = (self.coeffs[pos,1] + alpha*(2*self.coeffs[pos,2] + alpha*3*self.coeffs[pos,3]))/(self.x_list[pos] - self.x_list[pos-1])
+                alpha = old_div((x - self.x_list[pos-1]),(self.x_list[pos] - self.x_list[pos-1]))
+                dydx = old_div((self.coeffs[pos,1] + alpha*(2*self.coeffs[pos,2] + alpha*3*self.coeffs[pos,3])),(self.x_list[pos] - self.x_list[pos-1]))
             else:
                 alpha = x - self.x_list[self.n-1]
                 dydx = self.coeffs[pos,1] - self.coeffs[pos,2]*self.coeffs[pos,3]*np.exp(alpha*self.coeffs[pos,3])
@@ -970,8 +975,8 @@
                 # Do the "in bounds" evaluation points
                 i = pos[in_bnds]
                 coeffs_in = self.coeffs[i,:]
-                alpha = (x[in_bnds] - self.x_list[i-1])/(self.x_list[i] - self.x_list[i-1])
-                dydx[in_bnds] = (coeffs_in[:,1] + alpha*(2*coeffs_in[:,2] + alpha*3*coeffs_in[:,3]))/(self.x_list[i] - self.x_list[i-1])
+                alpha = old_div((x[in_bnds] - self.x_list[i-1]),(self.x_list[i] - self.x_list[i-1]))
+                dydx[in_bnds] = old_div((coeffs_in[:,1] + alpha*(2*coeffs_in[:,2] + alpha*3*coeffs_in[:,3])),(self.x_list[i] - self.x_list[i-1]))
 
                 # Do the "out of bounds" evaluation points
                 dydx[out_bot] = self.coeffs[0,1]
@@ -991,9 +996,9 @@
                 y = self.coeffs[0,0] + self.coeffs[0,1]*(x - self.x_list[0])
                 dydx = self.coeffs[0,1]
             elif (pos < self.n):
-                alpha = (x - self.x_list[pos-1])/(self.x_list[pos] - self.x_list[pos-1])
+                alpha = old_div((x - self.x_list[pos-1]),(self.x_list[pos] - self.x_list[pos-1]))
                 y = self.coeffs[pos,0] + alpha*(self.coeffs[pos,1] + alpha*(self.coeffs[pos,2] + alpha*self.coeffs[pos,3]))
-                dydx = (self.coeffs[pos,1] + alpha*(2*self.coeffs[pos,2] + alpha*3*self.coeffs[pos,3]))/(self.x_list[pos] - self.x_list[pos-1])
+                dydx = old_div((self.coeffs[pos,1] + alpha*(2*self.coeffs[pos,2] + alpha*3*self.coeffs[pos,3])),(self.x_list[pos] - self.x_list[pos-1]))
             else:
                 alpha = x - self.x_list[self.n-1]
                 y = self.coeffs[pos,0] + x*self.coeffs[pos,1] - self.coeffs[pos,2]*np.exp(alpha*self.coeffs[pos,3])
@@ -1011,9 +1016,9 @@
                 # Do the "in bounds" evaluation points
                 i = pos[in_bnds]
                 coeffs_in = self.coeffs[i,:]
-                alpha = (x[in_bnds] - self.x_list[i-1])/(self.x_list[i] - self.x_list[i-1])
+                alpha = old_div((x[in_bnds] - self.x_list[i-1]),(self.x_list[i] - self.x_list[i-1]))
                 y[in_bnds] = coeffs_in[:,0] + alpha*(coeffs_in[:,1] + alpha*(coeffs_in[:,2] + alpha*coeffs_in[:,3]))
-                dydx[in_bnds] = (coeffs_in[:,1] + alpha*(2*coeffs_in[:,2] + alpha*3*coeffs_in[:,3]))/(self.x_list[i] - self.x_list[i-1])
+                dydx[in_bnds] = old_div((coeffs_in[:,1] + alpha*(2*coeffs_in[:,2] + alpha*3*coeffs_in[:,3])),(self.x_list[i] - self.x_list[i-1]))
 
                 # Do the "out of bounds" evaluation points
                 y[out_bot] = self.coeffs[0,0] + self.coeffs[0,1]*(x[out_bot] - self.x_list[0])
@@ -1081,8 +1086,8 @@
             y_pos = self.ySearchFunc(self.y_list,y)
             y_pos[y_pos < 1] = 1
             y_pos[y_pos > self.y_n-1] = self.y_n-1
-        alpha = (x - self.x_list[x_pos-1])/(self.x_list[x_pos] - self.x_list[x_pos-1])
-        beta = (y - self.y_list[y_pos-1])/(self.y_list[y_pos] - self.y_list[y_pos-1])
+        alpha = old_div((x - self.x_list[x_pos-1]),(self.x_list[x_pos] - self.x_list[x_pos-1]))
+        beta = old_div((y - self.y_list[y_pos-1]),(self.y_list[y_pos] - self.y_list[y_pos-1]))
         f = (
              (1-alpha)*(1-beta)*self.f_values[x_pos-1,y_pos-1]
           +  (1-alpha)*beta*self.f_values[x_pos-1,y_pos]
@@ -1105,12 +1110,12 @@
             y_pos = self.ySearchFunc(self.y_list,y)
             y_pos[y_pos < 1] = 1
             y_pos[y_pos > self.y_n-1] = self.y_n-1
-        beta = (y - self.y_list[y_pos-1])/(self.y_list[y_pos] - self.y_list[y_pos-1])
-        dfdx = (
+        beta = old_div((y - self.y_list[y_pos-1]),(self.y_list[y_pos] - self.y_list[y_pos-1]))
+        dfdx = old_div((
               ((1-beta)*self.f_values[x_pos,y_pos-1]
             +  beta*self.f_values[x_pos,y_pos]) -
               ((1-beta)*self.f_values[x_pos-1,y_pos-1]
-            +  beta*self.f_values[x_pos-1,y_pos]))/(self.x_list[x_pos] - self.x_list[x_pos-1])
+            +  beta*self.f_values[x_pos-1,y_pos])),(self.x_list[x_pos] - self.x_list[x_pos-1]))
         return dfdx
 
     def _derY(self,x,y):
@@ -1128,12 +1133,12 @@
             y_pos = self.ySearchFunc(self.y_list,y)
             y_pos[y_pos < 1] = 1
             y_pos[y_pos > self.y_n-1] = self.y_n-1
-        alpha = (x - self.x_list[x_pos-1])/(self.x_list[x_pos] - self.x_list[x_pos-1])
-        dfdy = (
+        alpha = old_div((x - self.x_list[x_pos-1]),(self.x_list[x_pos] - self.x_list[x_pos-1]))
+        dfdy = old_div((
               ((1-alpha)*self.f_values[x_pos-1,y_pos]
             +  alpha*self.f_values[x_pos,y_pos]) -
               ((1-alpha)*self.f_values[x_pos-1,y_pos]
-            +  alpha*self.f_values[x_pos-1,y_pos-1]))/(self.y_list[y_pos] - self.y_list[y_pos-1])
+            +  alpha*self.f_values[x_pos-1,y_pos-1])),(self.y_list[y_pos] - self.y_list[y_pos-1]))
         return dfdy
 
 
@@ -1208,9 +1213,9 @@
             z_pos = self.zSearchFunc(self.z_list,z)
             z_pos[z_pos < 1] = 1
             z_pos[z_pos > self.z_n-1] = self.z_n-1
-        alpha = (x - self.x_list[x_pos-1])/(self.x_list[x_pos] - self.x_list[x_pos-1])
-        beta = (y - self.y_list[y_pos-1])/(self.y_list[y_pos] - self.y_list[y_pos-1])
-        gamma = (z - self.z_list[z_pos-1])/(self.z_list[z_pos] - self.z_list[z_pos-1])
+        alpha = old_div((x - self.x_list[x_pos-1]),(self.x_list[x_pos] - self.x_list[x_pos-1]))
+        beta = old_div((y - self.y_list[y_pos-1]),(self.y_list[y_pos] - self.y_list[y_pos-1]))
+        gamma = old_div((z - self.z_list[z_pos-1]),(self.z_list[z_pos] - self.z_list[z_pos-1]))
         f = (
              (1-alpha)*(1-beta)*(1-gamma)*self.f_values[x_pos-1,y_pos-1,z_pos-1]
           +  (1-alpha)*(1-beta)*gamma*self.f_values[x_pos-1,y_pos-1,z_pos]
@@ -1241,9 +1246,9 @@
             z_pos = self.zSearchFunc(self.z_list,z)
             z_pos[z_pos < 1] = 1
             z_pos[z_pos > self.z_n-1] = self.z_n-1
-        beta = (y - self.y_list[y_pos-1])/(self.y_list[y_pos] - self.y_list[y_pos-1])
-        gamma = (z - self.z_list[z_pos-1])/(self.z_list[z_pos] - self.z_list[z_pos-1])
-        dfdx = (
+        beta = old_div((y - self.y_list[y_pos-1]),(self.y_list[y_pos] - self.y_list[y_pos-1]))
+        gamma = old_div((z - self.z_list[z_pos-1]),(self.z_list[z_pos] - self.z_list[z_pos-1]))
+        dfdx = old_div((
            (  (1-beta)*(1-gamma)*self.f_values[x_pos,y_pos-1,z_pos-1]
            +  (1-beta)*gamma*self.f_values[x_pos,y_pos-1,z_pos]
            +  beta*(1-gamma)*self.f_values[x_pos,y_pos,z_pos-1]
@@ -1251,7 +1256,7 @@
            (  (1-beta)*(1-gamma)*self.f_values[x_pos-1,y_pos-1,z_pos-1]
            +  (1-beta)*gamma*self.f_values[x_pos-1,y_pos-1,z_pos]
            +  beta*(1-gamma)*self.f_values[x_pos-1,y_pos,z_pos-1]
-           +  beta*gamma*self.f_values[x_pos-1,y_pos,z_pos]))/(self.x_list[x_pos] - self.x_list[x_pos-1])
+           +  beta*gamma*self.f_values[x_pos-1,y_pos,z_pos])),(self.x_list[x_pos] - self.x_list[x_pos-1]))
         return dfdx
 
     def _derY(self,x,y,z):
@@ -1273,9 +1278,9 @@
             z_pos = self.zSearchFunc(self.z_list,z)
             z_pos[z_pos < 1] = 1
             z_pos[z_pos > self.z_n-1] = self.z_n-1
-        alpha = (x - self.x_list[x_pos-1])/(self.x_list[x_pos] - self.x_list[x_pos-1])
-        gamma = (z - self.z_list[z_pos-1])/(self.z_list[z_pos] - self.z_list[z_pos-1])
-        dfdy = (
+        alpha = old_div((x - self.x_list[x_pos-1]),(self.x_list[x_pos] - self.x_list[x_pos-1]))
+        gamma = old_div((z - self.z_list[z_pos-1]),(self.z_list[z_pos] - self.z_list[z_pos-1]))
+        dfdy = old_div((
            (  (1-alpha)*(1-gamma)*self.f_values[x_pos-1,y_pos,z_pos-1]
            +  (1-alpha)*gamma*self.f_values[x_pos-1,y_pos,z_pos]
            +  alpha*(1-gamma)*self.f_values[x_pos,y_pos,z_pos-1]
@@ -1283,7 +1288,7 @@
            (  (1-alpha)*(1-gamma)*self.f_values[x_pos-1,y_pos-1,z_pos-1]
            +  (1-alpha)*gamma*self.f_values[x_pos-1,y_pos-1,z_pos]
            +  alpha*(1-gamma)*self.f_values[x_pos,y_pos-1,z_pos-1]
-           +  alpha*gamma*self.f_values[x_pos,y_pos-1,z_pos]))/(self.y_list[y_pos] - self.y_list[y_pos-1])
+           +  alpha*gamma*self.f_values[x_pos,y_pos-1,z_pos])),(self.y_list[y_pos] - self.y_list[y_pos-1]))
         return dfdy
 
     def _derZ(self,x,y,z):
@@ -1305,9 +1310,9 @@
             z_pos = self.zSearchFunc(self.z_list,z)
             z_pos[z_pos < 1] = 1
             z_pos[z_pos > self.z_n-1] = self.z_n-1
-        alpha = (x - self.x_list[x_pos-1])/(self.x_list[x_pos] - self.x_list[x_pos-1])
-        beta = (y - self.y_list[y_pos-1])/(self.y_list[y_pos] - self.y_list[y_pos-1])
-        dfdz = (
+        alpha = old_div((x - self.x_list[x_pos-1]),(self.x_list[x_pos] - self.x_list[x_pos-1]))
+        beta = old_div((y - self.y_list[y_pos-1]),(self.y_list[y_pos] - self.y_list[y_pos-1]))
+        dfdz = old_div((
            (  (1-alpha)*(1-beta)*self.f_values[x_pos-1,y_pos-1,z_pos]
            +  (1-alpha)*beta*self.f_values[x_pos-1,y_pos,z_pos]
            +  alpha*(1-beta)*self.f_values[x_pos,y_pos-1,z_pos]
@@ -1315,7 +1320,7 @@
            (  (1-alpha)*(1-beta)*self.f_values[x_pos-1,y_pos-1,z_pos-1]
            +  (1-alpha)*beta*self.f_values[x_pos-1,y_pos,z_pos-1]
            +  alpha*(1-beta)*self.f_values[x_pos,y_pos-1,z_pos-1]
-           +  alpha*beta*self.f_values[x_pos,y_pos,z_pos-1]))/(self.z_list[z_pos] - self.z_list[z_pos-1])
+           +  alpha*beta*self.f_values[x_pos,y_pos,z_pos-1])),(self.z_list[z_pos] - self.z_list[z_pos-1]))
         return dfdz
 
 
@@ -1408,10 +1413,10 @@
         j = x_pos
         k = y_pos
         l = z_pos
-        alpha = (w - self.w_list[i-1])/(self.w_list[i] - self.w_list[i-1])
-        beta = (x - self.x_list[j-1])/(self.x_list[j] - self.x_list[j-1])
-        gamma = (y - self.y_list[k-1])/(self.y_list[k] - self.y_list[k-1])
-        delta = (z - self.z_list[l-1])/(self.z_list[l] - self.z_list[l-1])
+        alpha = old_div((w - self.w_list[i-1]),(self.w_list[i] - self.w_list[i-1]))
+        beta = old_div((x - self.x_list[j-1]),(self.x_list[j] - self.x_list[j-1]))
+        gamma = old_div((y - self.y_list[k-1]),(self.y_list[k] - self.y_list[k-1]))
+        delta = old_div((z - self.z_list[l-1]),(self.z_list[l] - self.z_list[l-1]))
         f = (
              (1-alpha)*((1-beta)*((1-gamma)*(1-delta)*self.f_values[i-1,j-1,k-1,l-1]
            + (1-gamma)*delta*self.f_values[i-1,j-1,k-1,l]
@@ -1458,10 +1463,10 @@
         j = x_pos
         k = y_pos
         l = z_pos
-        beta = (x - self.x_list[j-1])/(self.x_list[j] - self.x_list[j-1])
-        gamma = (y - self.y_list[k-1])/(self.y_list[k] - self.y_list[k-1])
-        delta = (z - self.z_list[l-1])/(self.z_list[l] - self.z_list[l-1])
-        dfdw = (
+        beta = old_div((x - self.x_list[j-1]),(self.x_list[j] - self.x_list[j-1]))
+        gamma = old_div((y - self.y_list[k-1]),(self.y_list[k] - self.y_list[k-1]))
+        delta = old_div((z - self.z_list[l-1]),(self.z_list[l] - self.z_list[l-1]))
+        dfdw = old_div((
           (  (1-beta)*(1-gamma)*(1-delta)*self.f_values[i,j-1,k-1,l-1]
            + (1-beta)*(1-gamma)*delta*self.f_values[i,j-1,k-1,l]
            + (1-beta)*gamma*(1-delta)*self.f_values[i,j-1,k,l-1]
@@ -1478,7 +1483,7 @@
            + beta*(1-gamma)*delta*self.f_values[i-1,j,k-1,l]
            + beta*gamma*(1-delta)*self.f_values[i-1,j,k,l-1]
            + beta*gamma*delta*self.f_values[i-1,j,k,l] )
-              )/(self.w_list[i] - self.w_list[i-1])
+              ),(self.w_list[i] - self.w_list[i-1]))
         return dfdw
 
     def _derX(self,w,x,y,z):
@@ -1508,10 +1513,10 @@
         j = x_pos
         k = y_pos
         l = z_pos
-        alpha = (w - self.w_list[i-1])/(self.w_list[i] - self.w_list[i-1])
-        gamma = (y - self.y_list[k-1])/(self.y_list[k] - self.y_list[k-1])
-        delta = (z - self.z_list[l-1])/(self.z_list[l] - self.z_list[l-1])
-        dfdx = (
+        alpha = old_div((w - self.w_list[i-1]),(self.w_list[i] - self.w_list[i-1]))
+        gamma = old_div((y - self.y_list[k-1]),(self.y_list[k] - self.y_list[k-1]))
+        delta = old_div((z - self.z_list[l-1]),(self.z_list[l] - self.z_list[l-1]))
+        dfdx = old_div((
           (  (1-alpha)*(1-gamma)*(1-delta)*self.f_values[i-1,j,k-1,l-1]
            + (1-alpha)*(1-gamma)*delta*self.f_values[i-1,j,k-1,l]
            + (1-alpha)*gamma*(1-delta)*self.f_values[i-1,j,k,l-1]
@@ -1528,7 +1533,7 @@
            + alpha*(1-gamma)*delta*self.f_values[i,j-1,k-1,l]
            + alpha*gamma*(1-delta)*self.f_values[i,j-1,k,l-1]
            + alpha*gamma*delta*self.f_values[i,j-1,k,l] )
-              )/(self.x_list[j] - self.x_list[j-1])
+              ),(self.x_list[j] - self.x_list[j-1]))
         return dfdx
 
     def _derY(self,w,x,y,z):
@@ -1558,10 +1563,10 @@
         j = x_pos
         k = y_pos
         l = z_pos
-        alpha = (w - self.w_list[i-1])/(self.w_list[i] - self.w_list[i-1])
-        beta = (x - self.x_list[j-1])/(self.x_list[j] - self.x_list[j-1])
-        delta = (z - self.z_list[l-1])/(self.z_list[l] - self.z_list[l-1])
-        dfdy = (
+        alpha = old_div((w - self.w_list[i-1]),(self.w_list[i] - self.w_list[i-1]))
+        beta = old_div((x - self.x_list[j-1]),(self.x_list[j] - self.x_list[j-1]))
+        delta = old_div((z - self.z_list[l-1]),(self.z_list[l] - self.z_list[l-1]))
+        dfdy = old_div((
           (  (1-alpha)*(1-beta)*(1-delta)*self.f_values[i-1,j-1,k,l-1]
            + (1-alpha)*(1-beta)*delta*self.f_values[i-1,j-1,k,l]
            + (1-alpha)*beta*(1-delta)*self.f_values[i-1,j,k,l-1]
@@ -1578,7 +1583,7 @@
            + alpha*(1-beta)*delta*self.f_values[i,j-1,k-1,l]
            + alpha*beta*(1-delta)*self.f_values[i,j,k-1,l-1]
            + alpha*beta*delta*self.f_values[i,j,k-1,l] )
-              )/(self.y_list[k] - self.y_list[k-1])
+              ),(self.y_list[k] - self.y_list[k-1]))
         return dfdy
 
     def _derZ(self,w,x,y,z):
@@ -1608,10 +1613,10 @@
         j = x_pos
         k = y_pos
         l = z_pos
-        alpha = (w - self.w_list[i-1])/(self.w_list[i] - self.w_list[i-1])
-        beta = (x - self.x_list[j-1])/(self.x_list[j] - self.x_list[j-1])
-        gamma = (y - self.y_list[k-1])/(self.y_list[k] - self.y_list[k-1])
-        dfdz = (
+        alpha = old_div((w - self.w_list[i-1]),(self.w_list[i] - self.w_list[i-1]))
+        beta = old_div((x - self.x_list[j-1]),(self.x_list[j] - self.x_list[j-1]))
+        gamma = old_div((y - self.y_list[k-1]),(self.y_list[k] - self.y_list[k-1]))
+        dfdz = old_div((
           (  (1-alpha)*(1-beta)*(1-gamma)*self.f_values[i-1,j-1,k-1,l]
            + (1-alpha)*(1-beta)*gamma*self.f_values[i-1,j-1,k,l]
            + (1-alpha)*beta*(1-gamma)*self.f_values[i-1,j,k-1,l]
@@ -1628,7 +1633,7 @@
            + alpha*(1-beta)*gamma*self.f_values[i,j-1,k,l-1]
            + alpha*beta*(1-gamma)*self.f_values[i,j,k-1,l-1]
            + alpha*beta*gamma*self.f_values[i,j,k,l-1] )
-              )/(self.z_list[l] - self.z_list[l-1])
+              ),(self.z_list[l] - self.z_list[l-1]))
         return dfdz
 
 
@@ -2193,7 +2198,7 @@
         '''
         if _isscalar(x):
             y_pos = max(min(np.searchsorted(self.y_list,y),self.y_n-1),1)
-            alpha = (y - self.y_list[y_pos-1])/(self.y_list[y_pos] - self.y_list[y_pos-1])
+            alpha = old_div((y - self.y_list[y_pos-1]),(self.y_list[y_pos] - self.y_list[y_pos-1]))
             f = (1-alpha)*self.xInterpolators[y_pos-1](x) + alpha*self.xInterpolators[y_pos](x)
         else:
             m = len(x)
@@ -2202,10 +2207,10 @@
             y_pos[y_pos < 1] = 1
             f = np.zeros(m) + np.nan
             if y.size > 0:
-                for i in xrange(1,self.y_n):
+                for i in range(1,self.y_n):
                     c = y_pos == i
                     if np.any(c):
-                        alpha = (y[c] - self.y_list[i-1])/(self.y_list[i] - self.y_list[i-1])
+                        alpha = old_div((y[c] - self.y_list[i-1]),(self.y_list[i] - self.y_list[i-1]))
                         f[c] = (1-alpha)*self.xInterpolators[i-1](x[c]) + alpha*self.xInterpolators[i](x[c])
         return f
 
@@ -2216,7 +2221,7 @@
         '''
         if _isscalar(x):
             y_pos = max(min(np.searchsorted(self.y_list,y),self.y_n-1),1)
-            alpha = (y - self.y_list[y_pos-1])/(self.y_list[y_pos] - self.y_list[y_pos-1])
+            alpha = old_div((y - self.y_list[y_pos-1]),(self.y_list[y_pos] - self.y_list[y_pos-1]))
             dfdx = (1-alpha)*self.xInterpolators[y_pos-1]._der(x) + alpha*self.xInterpolators[y_pos]._der(x)
         else:
             m = len(x)
@@ -2225,10 +2230,10 @@
             y_pos[y_pos < 1] = 1
             dfdx = np.zeros(m) + np.nan
             if y.size > 0:
-                for i in xrange(1,self.y_n):
+                for i in range(1,self.y_n):
                     c = y_pos == i
                     if np.any(c):
-                        alpha = (y[c] - self.y_list[i-1])/(self.y_list[i] - self.y_list[i-1])
+                        alpha = old_div((y[c] - self.y_list[i-1]),(self.y_list[i] - self.y_list[i-1]))
                         dfdx[c] = (1-alpha)*self.xInterpolators[i-1]._der(x[c]) + alpha*self.xInterpolators[i]._der(x[c])
         return dfdx
 
@@ -2239,7 +2244,7 @@
         '''
         if _isscalar(x):
             y_pos = max(min(np.searchsorted(self.y_list,y),self.y_n-1),1)
-            dfdy = (self.xInterpolators[y_pos](x) - self.xInterpolators[y_pos-1](x))/(self.y_list[y_pos] - self.y_list[y_pos-1])
+            dfdy = old_div((self.xInterpolators[y_pos](x) - self.xInterpolators[y_pos-1](x)),(self.y_list[y_pos] - self.y_list[y_pos-1]))
         else:
             m = len(x)
             y_pos = np.searchsorted(self.y_list,y)
@@ -2247,10 +2252,10 @@
             y_pos[y_pos < 1] = 1
             dfdy = np.zeros(m) + np.nan
             if y.size > 0:
-                for i in xrange(1,self.y_n):
+                for i in range(1,self.y_n):
                     c = y_pos == i
                     if np.any(c):
-                        dfdy[c] = (self.xInterpolators[i](x[c]) - self.xInterpolators[i-1](x[c]))/(self.y_list[i] - self.y_list[i-1])
+                        dfdy[c] = old_div((self.xInterpolators[i](x[c]) - self.xInterpolators[i-1](x[c])),(self.y_list[i] - self.y_list[i-1]))
         return dfdy
 
 
@@ -2295,8 +2300,8 @@
         if _isscalar(x):
             y_pos = max(min(np.searchsorted(self.y_list,y),self.y_n-1),1)
             z_pos = max(min(np.searchsorted(self.z_list,z),self.z_n-1),1)
-            alpha = (y - self.y_list[y_pos-1])/(self.y_list[y_pos] - self.y_list[y_pos-1])
-            beta = (z - self.z_list[z_pos-1])/(self.z_list[z_pos] - self.z_list[z_pos-1])
+            alpha = old_div((y - self.y_list[y_pos-1]),(self.y_list[y_pos] - self.y_list[y_pos-1]))
+            beta = old_div((z - self.z_list[z_pos-1]),(self.z_list[z_pos] - self.z_list[z_pos-1]))
             f = ((1-alpha)*(1-beta)*self.xInterpolators[y_pos-1][z_pos-1](x)
               + (1-alpha)*beta*self.xInterpolators[y_pos-1][z_pos](x)
               + alpha*(1-beta)*self.xInterpolators[y_pos][z_pos-1](x)
@@ -2310,12 +2315,12 @@
             z_pos[z_pos > self.z_n-1] = self.z_n-1
             z_pos[z_pos < 1] = 1
             f = np.zeros(m) + np.nan
-            for i in xrange(1,self.y_n):
-                for j in xrange(1,self.z_n):
+            for i in range(1,self.y_n):
+                for j in range(1,self.z_n):
                     c = np.logical_and(i == y_pos, j == z_pos)
                     if np.any(c):
-                        alpha = (y[c] - self.y_list[i-1])/(self.y_list[i] - self.y_list[i-1])
-                        beta = (z[c] - self.z_list[j-1])/(self.z_list[j] - self.z_list[j-1])
+                        alpha = old_div((y[c] - self.y_list[i-1]),(self.y_list[i] - self.y_list[i-1]))
+                        beta = old_div((z[c] - self.z_list[j-1]),(self.z_list[j] - self.z_list[j-1]))
                         f[c] = (
                           (1-alpha)*(1-beta)*self.xInterpolators[i-1][j-1](x[c])
                           + (1-alpha)*beta*self.xInterpolators[i-1][j](x[c])
@@ -2331,8 +2336,8 @@
         if _isscalar(x):
             y_pos = max(min(np.searchsorted(self.y_list,y),self.y_n-1),1)
             z_pos = max(min(np.searchsorted(self.z_list,z),self.z_n-1),1)
-            alpha = (y - self.y_list[y_pos-1])/(self.y_list[y_pos] - self.y_list[y_pos-1])
-            beta = (z - self.z_list[z_pos-1])/(self.z_list[z_pos] - self.z_list[z_pos-1])
+            alpha = old_div((y - self.y_list[y_pos-1]),(self.y_list[y_pos] - self.y_list[y_pos-1]))
+            beta = old_div((z - self.z_list[z_pos-1]),(self.z_list[z_pos] - self.z_list[z_pos-1]))
             dfdx = ((1-alpha)*(1-beta)*self.xInterpolators[y_pos-1][z_pos-1]._der(x)
               + (1-alpha)*beta*self.xInterpolators[y_pos-1][z_pos]._der(x)
               + alpha*(1-beta)*self.xInterpolators[y_pos][z_pos-1]._der(x)
@@ -2346,12 +2351,12 @@
             z_pos[z_pos > self.z_n-1] = self.z_n-1
             z_pos[z_pos < 1] = 1
             dfdx = np.zeros(m) + np.nan
-            for i in xrange(1,self.y_n):
-                for j in xrange(1,self.z_n):
+            for i in range(1,self.y_n):
+                for j in range(1,self.z_n):
                     c = np.logical_and(i == y_pos, j == z_pos)
                     if np.any(c):
-                        alpha = (y[c] - self.y_list[i-1])/(self.y_list[i] - self.y_list[i-1])
-                        beta = (z[c] - self.z_list[j-1])/(self.z_list[j] - self.z_list[j-1])
+                        alpha = old_div((y[c] - self.y_list[i-1]),(self.y_list[i] - self.y_list[i-1]))
+                        beta = old_div((z[c] - self.z_list[j-1]),(self.z_list[j] - self.z_list[j-1]))
                         dfdx[c] = (
                           (1-alpha)*(1-beta)*self.xInterpolators[i-1][j-1]._der(x[c])
                           + (1-alpha)*beta*self.xInterpolators[i-1][j]._der(x[c])
@@ -2367,9 +2372,9 @@
         if _isscalar(x):
             y_pos = max(min(np.searchsorted(self.y_list,y),self.y_n-1),1)
             z_pos = max(min(np.searchsorted(self.z_list,z),self.z_n-1),1)
-            beta = (z - self.z_list[z_pos-1])/(self.z_list[z_pos] - self.z_list[z_pos-1])
-            dfdy = (((1-beta)*self.xInterpolators[y_pos][z_pos-1](x) + beta*self.xInterpolators[y_pos][z_pos](x))
-                 -  ((1-beta)*self.xInterpolators[y_pos-1][z_pos-1](x) + beta*self.xInterpolators[y_pos-1][z_pos](x)))/(self.y_list[y_pos] - self.y_list[y_pos-1])
+            beta = old_div((z - self.z_list[z_pos-1]),(self.z_list[z_pos] - self.z_list[z_pos-1]))
+            dfdy = old_div((((1-beta)*self.xInterpolators[y_pos][z_pos-1](x) + beta*self.xInterpolators[y_pos][z_pos](x))
+                 -  ((1-beta)*self.xInterpolators[y_pos-1][z_pos-1](x) + beta*self.xInterpolators[y_pos-1][z_pos](x))),(self.y_list[y_pos] - self.y_list[y_pos-1]))
         else:
             m = len(x)
             y_pos = np.searchsorted(self.y_list,y)
@@ -2379,13 +2384,13 @@
             z_pos[z_pos > self.z_n-1] = self.z_n-1
             z_pos[z_pos < 1] = 1
             dfdy = np.zeros(m) + np.nan
-            for i in xrange(1,self.y_n):
-                for j in xrange(1,self.z_n):
+            for i in range(1,self.y_n):
+                for j in range(1,self.z_n):
                     c = np.logical_and(i == y_pos, j == z_pos)
                     if np.any(c):
-                        beta = (z[c] - self.z_list[j-1])/(self.z_list[j] - self.z_list[j-1])
-                        dfdy[c] = (((1-beta)*self.xInterpolators[i][j-1](x[c]) + beta*self.xInterpolators[i][j](x[c]))
-                                -  ((1-beta)*self.xInterpolators[i-1][j-1](x[c]) + beta*self.xInterpolators[i-1][j](x[c])))/(self.y_list[i] - self.y_list[i-1])
+                        beta = old_div((z[c] - self.z_list[j-1]),(self.z_list[j] - self.z_list[j-1]))
+                        dfdy[c] = old_div((((1-beta)*self.xInterpolators[i][j-1](x[c]) + beta*self.xInterpolators[i][j](x[c]))
+                                -  ((1-beta)*self.xInterpolators[i-1][j-1](x[c]) + beta*self.xInterpolators[i-1][j](x[c]))),(self.y_list[i] - self.y_list[i-1]))
         return dfdy
 
     def _derZ(self,x,y,z):
@@ -2396,9 +2401,9 @@
         if _isscalar(x):
             y_pos = max(min(np.searchsorted(self.y_list,y),self.y_n-1),1)
             z_pos = max(min(np.searchsorted(self.z_list,z),self.z_n-1),1)
-            alpha = (y - self.y_list[y_pos-1])/(self.y_list[y_pos] - self.y_list[y_pos-1])
-            dfdz = (((1-alpha)*self.xInterpolators[y_pos-1][z_pos](x) + alpha*self.xInterpolators[y_pos][z_pos](x))
-                 -  ((1-alpha)*self.xInterpolators[y_pos-1][z_pos-1](x) + alpha*self.xInterpolators[y_pos][z_pos-1](x)))/(self.z_list[z_pos] - self.z_list[z_pos-1])
+            alpha = old_div((y - self.y_list[y_pos-1]),(self.y_list[y_pos] - self.y_list[y_pos-1]))
+            dfdz = old_div((((1-alpha)*self.xInterpolators[y_pos-1][z_pos](x) + alpha*self.xInterpolators[y_pos][z_pos](x))
+                 -  ((1-alpha)*self.xInterpolators[y_pos-1][z_pos-1](x) + alpha*self.xInterpolators[y_pos][z_pos-1](x))),(self.z_list[z_pos] - self.z_list[z_pos-1]))
         else:
             m = len(x)
             y_pos = np.searchsorted(self.y_list,y)
@@ -2408,13 +2413,13 @@
             z_pos[z_pos > self.z_n-1] = self.z_n-1
             z_pos[z_pos < 1] = 1
             dfdz = np.zeros(m) + np.nan
-            for i in xrange(1,self.y_n):
-                for j in xrange(1,self.z_n):
+            for i in range(1,self.y_n):
+                for j in range(1,self.z_n):
                     c = np.logical_and(i == y_pos, j == z_pos)
                     if np.any(c):
-                        alpha = (y[c] - self.y_list[i-1])/(self.y_list[i] - self.y_list[i-1])
-                        dfdz[c] = (((1-alpha)*self.xInterpolators[i-1][j](x[c]) + alpha*self.xInterpolators[i][j](x[c]))
-                                -  ((1-alpha)*self.xInterpolators[i-1][j-1](x[c]) + alpha*self.xInterpolators[i][j-1](x[c])))/(self.z_list[j] - self.z_list[j-1])
+                        alpha = old_div((y[c] - self.y_list[i-1]),(self.y_list[i] - self.y_list[i-1]))
+                        dfdz[c] = old_div((((1-alpha)*self.xInterpolators[i-1][j](x[c]) + alpha*self.xInterpolators[i][j](x[c]))
+                                -  ((1-alpha)*self.xInterpolators[i-1][j-1](x[c]) + alpha*self.xInterpolators[i][j-1](x[c]))),(self.z_list[j] - self.z_list[j-1]))
         return dfdz
 
 
@@ -2464,9 +2469,9 @@
             x_pos = max(min(np.searchsorted(self.x_list,x),self.x_n-1),1)
             y_pos = max(min(np.searchsorted(self.y_list,y),self.y_n-1),1)
             z_pos = max(min(np.searchsorted(self.z_list,z),self.z_n-1),1)
-            alpha = (x - self.x_list[x_pos-1])/(self.x_list[x_pos] - self.x_list[x_pos-1])
-            beta = (y - self.y_list[y_pos-1])/(self.y_list[y_pos] - self.y_list[y_pos-1])
-            gamma = (z - self.z_list[z_pos-1])/(self.z_list[z_pos] - self.z_list[z_pos-1])
+            alpha = old_div((x - self.x_list[x_pos-1]),(self.x_list[x_pos] - self.x_list[x_pos-1]))
+            beta = old_div((y - self.y_list[y_pos-1]),(self.y_list[y_pos] - self.y_list[y_pos-1]))
+            gamma = old_div((z - self.z_list[z_pos-1]),(self.z_list[z_pos] - self.z_list[z_pos-1]))
             f = (
                 (1-alpha)*(1-beta)*(1-gamma)*self.wInterpolators[x_pos-1][y_pos-1][z_pos-1](w)
               + (1-alpha)*(1-beta)*gamma*self.wInterpolators[x_pos-1][y_pos-1][z_pos](w)
@@ -2487,14 +2492,14 @@
             z_pos[z_pos > self.z_n-1] = self.z_n-1
             z_pos[z_pos < 1] = 1
             f = np.zeros(m) + np.nan
-            for i in xrange(1,self.x_n):
-                for j in xrange(1,self.y_n):
-                    for k in xrange(1,self.z_n):
+            for i in range(1,self.x_n):
+                for j in range(1,self.y_n):
+                    for k in range(1,self.z_n):
                         c = np.logical_and(np.logical_and(i == x_pos, j == y_pos),k == z_pos)
                         if np.any(c):
-                            alpha = (x[c] - self.x_list[i-1])/(self.x_list[i] - self.x_list[i-1])
-                            beta = (y[c] - self.y_list[j-1])/(self.y_list[j] - self.y_list[j-1])
-                            gamma = (z[c] - self.z_list[k-1])/(self.z_list[k] - self.z_list[k-1])
+                            alpha = old_div((x[c] - self.x_list[i-1]),(self.x_list[i] - self.x_list[i-1]))
+                            beta = old_div((y[c] - self.y_list[j-1]),(self.y_list[j] - self.y_list[j-1]))
+                            gamma = old_div((z[c] - self.z_list[k-1]),(self.z_list[k] - self.z_list[k-1]))
                             f[c] = (
                                 (1-alpha)*(1-beta)*(1-gamma)*self.wInterpolators[i-1][j-1][k-1](w[c])
                               + (1-alpha)*(1-beta)*gamma*self.wInterpolators[i-1][j-1][k](w[c])
@@ -2515,9 +2520,9 @@
             x_pos = max(min(np.searchsorted(self.x_list,x),self.x_n-1),1)
             y_pos = max(min(np.searchsorted(self.y_list,y),self.y_n-1),1)
             z_pos = max(min(np.searchsorted(self.z_list,z),self.z_n-1),1)
-            alpha = (x - self.x_list[x_pos-1])/(self.x_list[x_pos] - self.x_list[x_pos-1])
-            beta = (y - self.y_list[y_pos-1])/(self.y_list[y_pos] - self.y_list[y_pos-1])
-            gamma = (z - self.z_list[z_pos-1])/(self.z_list[z_pos] - self.z_list[z_pos-1])
+            alpha = old_div((x - self.x_list[x_pos-1]),(self.x_list[x_pos] - self.x_list[x_pos-1]))
+            beta = old_div((y - self.y_list[y_pos-1]),(self.y_list[y_pos] - self.y_list[y_pos-1]))
+            gamma = old_div((z - self.z_list[z_pos-1]),(self.z_list[z_pos] - self.z_list[z_pos-1]))
             dfdw = (
                 (1-alpha)*(1-beta)*(1-gamma)*self.wInterpolators[x_pos-1][y_pos-1][z_pos-1]._der(w)
               + (1-alpha)*(1-beta)*gamma*self.wInterpolators[x_pos-1][y_pos-1][z_pos]._der(w)
@@ -2538,14 +2543,14 @@
             z_pos[z_pos > self.z_n-1] = self.z_n-1
             z_pos[z_pos < 1] = 1
             dfdw = np.zeros(m) + np.nan
-            for i in xrange(1,self.x_n):
-                for j in xrange(1,self.y_n):
-                    for k in xrange(1,self.z_n):
+            for i in range(1,self.x_n):
+                for j in range(1,self.y_n):
+                    for k in range(1,self.z_n):
                         c = np.logical_and(np.logical_and(i == x_pos, j == y_pos),k == z_pos)
                         if np.any(c):
-                            alpha = (x[c] - self.x_list[i-1])/(self.x_list[i] - self.x_list[i-1])
-                            beta = (y[c] - self.y_list[j-1])/(self.y_list[j] - self.y_list[j-1])
-                            gamma = (z[c] - self.z_list[k-1])/(self.z_list[k] - self.z_list[k-1])
+                            alpha = old_div((x[c] - self.x_list[i-1]),(self.x_list[i] - self.x_list[i-1]))
+                            beta = old_div((y[c] - self.y_list[j-1]),(self.y_list[j] - self.y_list[j-1]))
+                            gamma = old_div((z[c] - self.z_list[k-1]),(self.z_list[k] - self.z_list[k-1]))
                             dfdw[c] = (
                                 (1-alpha)*(1-beta)*(1-gamma)*self.wInterpolators[i-1][j-1][k-1]._der(w[c])
                               + (1-alpha)*(1-beta)*gamma*self.wInterpolators[i-1][j-1][k]._der(w[c])
@@ -2566,9 +2571,9 @@
             x_pos = max(min(np.searchsorted(self.x_list,x),self.x_n-1),1)
             y_pos = max(min(np.searchsorted(self.y_list,y),self.y_n-1),1)
             z_pos = max(min(np.searchsorted(self.z_list,z),self.z_n-1),1)
-            beta = (y - self.y_list[y_pos-1])/(self.y_list[y_pos] - self.y_list[y_pos-1])
-            gamma = (z - self.z_list[z_pos-1])/(self.z_list[z_pos] - self.z_list[z_pos-1])
-            dfdx = (
+            beta = old_div((y - self.y_list[y_pos-1]),(self.y_list[y_pos] - self.y_list[y_pos-1]))
+            gamma = old_div((z - self.z_list[z_pos-1]),(self.z_list[z_pos] - self.z_list[z_pos-1]))
+            dfdx = old_div((
              ((1-beta)*(1-gamma)*self.wInterpolators[x_pos][y_pos-1][z_pos-1](w)
               + (1-beta)*gamma*self.wInterpolators[x_pos][y_pos-1][z_pos](w)
               + beta*(1-gamma)*self.wInterpolators[x_pos][y_pos][z_pos-1](w)
@@ -2576,7 +2581,7 @@
               ((1-beta)*(1-gamma)*self.wInterpolators[x_pos-1][y_pos-1][z_pos-1](w)
               + (1-beta)*gamma*self.wInterpolators[x_pos-1][y_pos-1][z_pos](w)
               + beta*(1-gamma)*self.wInterpolators[x_pos-1][y_pos][z_pos-1](w)
-              + beta*gamma*self.wInterpolators[x_pos-1][y_pos][z_pos](w)))/(self.x_list[x_pos] - self.x_list[x_pos-1])
+              + beta*gamma*self.wInterpolators[x_pos-1][y_pos][z_pos](w))),(self.x_list[x_pos] - self.x_list[x_pos-1]))
         else:
             m = len(x)
             x_pos = np.searchsorted(self.x_list,x)
@@ -2588,14 +2593,14 @@
             z_pos[z_pos > self.z_n-1] = self.z_n-1
             z_pos[z_pos < 1] = 1
             dfdx = np.zeros(m) + np.nan
-            for i in xrange(1,self.x_n):
-                for j in xrange(1,self.y_n):
-                    for k in xrange(1,self.z_n):
+            for i in range(1,self.x_n):
+                for j in range(1,self.y_n):
+                    for k in range(1,self.z_n):
                         c = np.logical_and(np.logical_and(i == x_pos, j == y_pos),k == z_pos)
                         if np.any(c):
-                            beta = (y[c] - self.y_list[j-1])/(self.y_list[j] - self.y_list[j-1])
-                            gamma = (z[c] - self.z_list[k-1])/(self.z_list[k] - self.z_list[k-1])
-                            dfdx[c] = (
+                            beta = old_div((y[c] - self.y_list[j-1]),(self.y_list[j] - self.y_list[j-1]))
+                            gamma = old_div((z[c] - self.z_list[k-1]),(self.z_list[k] - self.z_list[k-1]))
+                            dfdx[c] = old_div((
                               ((1-beta)*(1-gamma)*self.wInterpolators[i][j-1][k-1](w[c])
                             + (1-beta)*gamma*self.wInterpolators[i][j-1][k](w[c])
                             + beta*(1-gamma)*self.wInterpolators[i][j][k-1](w[c])
@@ -2603,7 +2608,7 @@
                              ((1-beta)*(1-gamma)*self.wInterpolators[i-1][j-1][k-1](w[c])
                             + (1-beta)*gamma*self.wInterpolators[i-1][j-1][k](w[c])
                             + beta*(1-gamma)*self.wInterpolators[i-1][j][k-1](w[c])
-                            + beta*gamma*self.wInterpolators[i-1][j][k](w[c])))/(self.x_list[i] - self.x_list[i-1])
+                            + beta*gamma*self.wInterpolators[i-1][j][k](w[c]))),(self.x_list[i] - self.x_list[i-1]))
         return dfdx
 
     def _derY(self,w,x,y,z):
@@ -2615,9 +2620,9 @@
             x_pos = max(min(np.searchsorted(self.x_list,x),self.x_n-1),1)
             y_pos = max(min(np.searchsorted(self.y_list,y),self.y_n-1),1)
             z_pos = max(min(np.searchsorted(self.z_list,z),self.z_n-1),1)
-            alpha = (x - self.x_list[x_pos-1])/(self.y_list[x_pos] - self.x_list[x_pos-1])
-            gamma = (z - self.z_list[z_pos-1])/(self.z_list[z_pos] - self.z_list[z_pos-1])
-            dfdy = (
+            alpha = old_div((x - self.x_list[x_pos-1]),(self.y_list[x_pos] - self.x_list[x_pos-1]))
+            gamma = old_div((z - self.z_list[z_pos-1]),(self.z_list[z_pos] - self.z_list[z_pos-1]))
+            dfdy = old_div((
              ((1-alpha)*(1-gamma)*self.wInterpolators[x_pos-1][y_pos][z_pos-1](w)
               + (1-alpha)*gamma*self.wInterpolators[x_pos-1][y_pos][z_pos](w)
               + alpha*(1-gamma)*self.wInterpolators[x_pos][y_pos][z_pos-1](w)
@@ -2625,7 +2630,7 @@
               ((1-alpha)*(1-gamma)*self.wInterpolators[x_pos-1][y_pos-1][z_pos-1](w)
               + (1-alpha)*gamma*self.wInterpolators[x_pos-1][y_pos-1][z_pos](w)
               + alpha*(1-gamma)*self.wInterpolators[x_pos][y_pos-1][z_pos-1](w)
-              + alpha*gamma*self.wInterpolators[x_pos][y_pos-1][z_pos](w)))/(self.y_list[y_pos] - self.y_list[y_pos-1])
+              + alpha*gamma*self.wInterpolators[x_pos][y_pos-1][z_pos](w))),(self.y_list[y_pos] - self.y_list[y_pos-1]))
         else:
             m = len(x)
             x_pos = np.searchsorted(self.x_list,x)
@@ -2637,14 +2642,14 @@
             z_pos[z_pos > self.z_n-1] = self.z_n-1
             z_pos[z_pos < 1] = 1
             dfdy = np.zeros(m) + np.nan
-            for i in xrange(1,self.x_n):
-                for j in xrange(1,self.y_n):
-                    for k in xrange(1,self.z_n):
+            for i in range(1,self.x_n):
+                for j in range(1,self.y_n):
+                    for k in range(1,self.z_n):
                         c = np.logical_and(np.logical_and(i == x_pos, j == y_pos),k == z_pos)
                         if np.any(c):
-                            alpha = (x[c] - self.x_list[i-1])/(self.x_list[i] - self.x_list[i-1])
-                            gamma = (z[c] - self.z_list[k-1])/(self.z_list[k] - self.z_list[k-1])
-                            dfdy[c] = (
+                            alpha = old_div((x[c] - self.x_list[i-1]),(self.x_list[i] - self.x_list[i-1]))
+                            gamma = old_div((z[c] - self.z_list[k-1]),(self.z_list[k] - self.z_list[k-1]))
+                            dfdy[c] = old_div((
                                   ((1-alpha)*(1-gamma)*self.wInterpolators[i-1][j][k-1](w[c])
                                  + (1-alpha)*gamma*self.wInterpolators[i-1][j][k](w[c])
                                  + alpha*(1-gamma)*self.wInterpolators[i][j][k-1](w[c])
@@ -2652,7 +2657,7 @@
                                   ((1-alpha)*(1-gamma)*self.wInterpolators[i-1][j-1][k-1](w[c])
                                  + (1-alpha)*gamma*self.wInterpolators[i-1][j-1][k](w[c])
                                  + alpha*(1-gamma)*self.wInterpolators[i][j-1][k-1](w[c])
-                                 + alpha*gamma*self.wInterpolators[i][j-1][k](w[c])))/(self.y_list[j] - self.y_list[j-1])
+                                 + alpha*gamma*self.wInterpolators[i][j-1][k](w[c]))),(self.y_list[j] - self.y_list[j-1]))
         return dfdy
 
     def _derZ(self,w,x,y,z):
@@ -2664,9 +2669,9 @@
             x_pos = max(min(np.searchsorted(self.x_list,x),self.x_n-1),1)
             y_pos = max(min(np.searchsorted(self.y_list,y),self.y_n-1),1)
             z_pos = max(min(np.searchsorted(self.z_list,z),self.z_n-1),1)
-            alpha = (x - self.x_list[x_pos-1])/(self.y_list[x_pos] - self.x_list[x_pos-1])
-            beta = (y - self.y_list[y_pos-1])/(self.y_list[y_pos] - self.y_list[y_pos-1])
-            dfdz = (
+            alpha = old_div((x - self.x_list[x_pos-1]),(self.y_list[x_pos] - self.x_list[x_pos-1]))
+            beta = old_div((y - self.y_list[y_pos-1]),(self.y_list[y_pos] - self.y_list[y_pos-1]))
+            dfdz = old_div((
              ((1-alpha)*(1-beta)*self.wInterpolators[x_pos-1][y_pos-1][z_pos](w)
               + (1-alpha)*beta*self.wInterpolators[x_pos-1][y_pos][z_pos](w)
               + alpha*(1-beta)*self.wInterpolators[x_pos][y_pos-1][z_pos](w)
@@ -2674,7 +2679,7 @@
               ((1-alpha)*(1-beta)*self.wInterpolators[x_pos-1][y_pos-1][z_pos-1](w)
               + (1-alpha)*beta*self.wInterpolators[x_pos-1][y_pos][z_pos-1](w)
               + alpha*(1-beta)*self.wInterpolators[x_pos][y_pos-1][z_pos-1](w)
-              + alpha*beta*self.wInterpolators[x_pos][y_pos][z_pos-1](w)))/(self.z_list[z_pos] - self.z_list[z_pos-1])
+              + alpha*beta*self.wInterpolators[x_pos][y_pos][z_pos-1](w))),(self.z_list[z_pos] - self.z_list[z_pos-1]))
         else:
             m = len(x)
             x_pos = np.searchsorted(self.x_list,x)
@@ -2686,14 +2691,14 @@
             z_pos[z_pos > self.z_n-1] = self.z_n-1
             z_pos[z_pos < 1] = 1
             dfdz = np.zeros(m) + np.nan
-            for i in xrange(1,self.x_n):
-                for j in xrange(1,self.y_n):
-                    for k in xrange(1,self.z_n):
+            for i in range(1,self.x_n):
+                for j in range(1,self.y_n):
+                    for k in range(1,self.z_n):
                         c = np.logical_and(np.logical_and(i == x_pos, j == y_pos),k == z_pos)
                         if np.any(c):
-                            alpha = (x[c] - self.x_list[i-1])/(self.x_list[i] - self.x_list[i-1])
-                            beta = (y[c] - self.y_list[j-1])/(self.y_list[j] - self.y_list[j-1])
-                            dfdz[c] = (
+                            alpha = old_div((x[c] - self.x_list[i-1]),(self.x_list[i] - self.x_list[i-1]))
+                            beta = old_div((y[c] - self.y_list[j-1]),(self.y_list[j] - self.y_list[j-1]))
+                            dfdz[c] = old_div((
                                   ((1-alpha)*(1-beta)*self.wInterpolators[i-1][j-1][k](w[c])
                                  + (1-alpha)*beta*self.wInterpolators[i-1][j][k](w[c])
                                  + alpha*(1-beta)*self.wInterpolators[i][j-1][k](w[c])
@@ -2701,7 +2706,7 @@
                                   ((1-alpha)*(1-beta)*self.wInterpolators[i-1][j-1][k-1](w[c])
                                  + (1-alpha)*beta*self.wInterpolators[i-1][j][k-1](w[c])
                                  + alpha*(1-beta)*self.wInterpolators[i][j-1][k-1](w[c])
-                                 + alpha*beta*self.wInterpolators[i][j][k-1](w[c])))/(self.z_list[k] - self.z_list[k-1])
+                                 + alpha*beta*self.wInterpolators[i][j][k-1](w[c]))),(self.z_list[k] - self.z_list[k-1]))
         return dfdz
 
 
@@ -2744,7 +2749,7 @@
         '''
         if _isscalar(x):
             z_pos = max(min(np.searchsorted(self.z_list,z),self.z_n-1),1)
-            alpha = (z - self.z_list[z_pos-1])/(self.z_list[z_pos] - self.z_list[z_pos-1])
+            alpha = old_div((z - self.z_list[z_pos-1]),(self.z_list[z_pos] - self.z_list[z_pos-1]))
             f = (1-alpha)*self.xyInterpolators[z_pos-1](x,y) + alpha*self.xyInterpolators[z_pos](x,y)
         else:
             m = len(x)
@@ -2753,10 +2758,10 @@
             z_pos[z_pos < 1] = 1
             f = np.zeros(m) + np.nan
             if x.size > 0:
-                for i in xrange(1,self.z_n):
+                for i in range(1,self.z_n):
                     c = z_pos == i
                     if np.any(c):
-                        alpha = (z[c] - self.z_list[i-1])/(self.z_list[i] - self.z_list[i-1])
+                        alpha = old_div((z[c] - self.z_list[i-1]),(self.z_list[i] - self.z_list[i-1]))
                         f[c] = (1-alpha)*self.xyInterpolators[i-1](x[c],y[c]) + alpha*self.xyInterpolators[i](x[c],y[c])
         return f
 
@@ -2767,7 +2772,7 @@
         '''
         if _isscalar(x):
             z_pos = max(min(np.searchsorted(self.z_list,z),self.z_n-1),1)
-            alpha = (z - self.z_list[z_pos-1])/(self.z_list[z_pos] - self.z_list[z_pos-1])
+            alpha = old_div((z - self.z_list[z_pos-1]),(self.z_list[z_pos] - self.z_list[z_pos-1]))
             dfdx = (1-alpha)*self.xyInterpolators[z_pos-1].derivativeX(x,y) + alpha*self.xyInterpolators[z_pos].derivativeX(x,y)
         else:
             m = len(x)
@@ -2776,10 +2781,10 @@
             z_pos[z_pos < 1] = 1
             dfdx = np.zeros(m) + np.nan
             if x.size > 0:
-                for i in xrange(1,self.z_n):
+                for i in range(1,self.z_n):
                     c = z_pos == i
                     if np.any(c):
-                        alpha = (z[c] - self.z_list[i-1])/(self.z_list[i] - self.z_list[i-1])
+                        alpha = old_div((z[c] - self.z_list[i-1]),(self.z_list[i] - self.z_list[i-1]))
                         dfdx[c] = (1-alpha)*self.xyInterpolators[i-1].derivativeX(x[c],y[c]) + alpha*self.xyInterpolators[i].derivativeX(x[c],y[c])
         return dfdx
 
@@ -2790,7 +2795,7 @@
         '''
         if _isscalar(x):
             z_pos = max(min(np.searchsorted(self.z_list,z),self.z_n-1),1)
-            alpha = (z - self.z_list[z_pos-1])/(self.z_list[z_pos] - self.z_list[z_pos-1])
+            alpha = old_div((z - self.z_list[z_pos-1]),(self.z_list[z_pos] - self.z_list[z_pos-1]))
             dfdy = (1-alpha)*self.xyInterpolators[z_pos-1].derivativeY(x,y) + alpha*self.xyInterpolators[z_pos].derivativeY(x,y)
         else:
             m = len(x)
@@ -2799,10 +2804,10 @@
             z_pos[z_pos < 1] = 1
             dfdy = np.zeros(m) + np.nan
             if x.size > 0:
-                for i in xrange(1,self.z_n):
+                for i in range(1,self.z_n):
                     c = z_pos == i
                     if np.any(c):
-                        alpha = (z[c] - self.z_list[i-1])/(self.z_list[i] - self.z_list[i-1])
+                        alpha = old_div((z[c] - self.z_list[i-1]),(self.z_list[i] - self.z_list[i-1]))
                         dfdy[c] = (1-alpha)*self.xyInterpolators[i-1].derivativeY(x[c],y[c]) + alpha*self.xyInterpolators[i].derivativeY(x[c],y[c])
         return dfdy
 
@@ -2813,7 +2818,7 @@
         '''
         if _isscalar(x):
             z_pos = max(min(np.searchsorted(self.z_list,z),self.z_n-1),1)
-            dfdz = (self.xyInterpolators[z_pos].derivativeX(x,y) - self.xyInterpolators[z_pos-1].derivativeX(x,y))/(self.z_list[z_pos] - self.z_list[z_pos-1])
+            dfdz = old_div((self.xyInterpolators[z_pos].derivativeX(x,y) - self.xyInterpolators[z_pos-1].derivativeX(x,y)),(self.z_list[z_pos] - self.z_list[z_pos-1]))
         else:
             m = len(x)
             z_pos = np.searchsorted(self.z_list,z)
@@ -2821,10 +2826,10 @@
             z_pos[z_pos < 1] = 1
             dfdz = np.zeros(m) + np.nan
             if x.size > 0:
-                for i in xrange(1,self.z_n):
+                for i in range(1,self.z_n):
                     c = z_pos == i
                     if np.any(c):
-                        dfdz[c] = (self.xyInterpolators[i](x[c],y[c]) - self.xyInterpolators[i-1](x[c],y[c]))/(self.z_list[i] - self.z_list[i-1])
+                        dfdz[c] = old_div((self.xyInterpolators[i](x[c],y[c]) - self.xyInterpolators[i-1](x[c],y[c])),(self.z_list[i] - self.z_list[i-1]))
         return dfdz
 
 class BilinearInterpOnInterp2D(HARKinterpolator4D):
@@ -2872,8 +2877,8 @@
         if _isscalar(x):
             y_pos = max(min(np.searchsorted(self.y_list,y),self.y_n-1),1)
             z_pos = max(min(np.searchsorted(self.z_list,z),self.z_n-1),1)
-            alpha = (y - self.y_list[y_pos-1])/(self.y_list[y_pos] - self.y_list[y_pos-1])
-            beta = (z - self.z_list[z_pos-1])/(self.z_list[z_pos] - self.z_list[z_pos-1])
+            alpha = old_div((y - self.y_list[y_pos-1]),(self.y_list[y_pos] - self.y_list[y_pos-1]))
+            beta = old_div((z - self.z_list[z_pos-1]),(self.z_list[z_pos] - self.z_list[z_pos-1]))
             f = ((1-alpha)*(1-beta)*self.wxInterpolators[y_pos-1][z_pos-1](w,x)
               + (1-alpha)*beta*self.wxInterpolators[y_pos-1][z_pos](w,x)
               + alpha*(1-beta)*self.wxInterpolators[y_pos][z_pos-1](w,x)
@@ -2887,12 +2892,12 @@
             z_pos[z_pos > self.z_n-1] = self.z_n-1
             z_pos[z_pos < 1] = 1
             f = np.zeros(m) + np.nan
-            for i in xrange(1,self.y_n):
-                for j in xrange(1,self.z_n):
+            for i in range(1,self.y_n):
+                for j in range(1,self.z_n):
                     c = np.logical_and(i == y_pos, j == z_pos)
                     if np.any(c):
-                        alpha = (y[c] - self.y_list[i-1])/(self.y_list[i] - self.y_list[i-1])
-                        beta = (z[c] - self.z_list[j-1])/(self.z_list[j] - self.z_list[j-1])
+                        alpha = old_div((y[c] - self.y_list[i-1]),(self.y_list[i] - self.y_list[i-1]))
+                        beta = old_div((z[c] - self.z_list[j-1]),(self.z_list[j] - self.z_list[j-1]))
                         f[c] = (
                           (1-alpha)*(1-beta)*self.wxInterpolators[i-1][j-1](w[c],x[c])
                           + (1-alpha)*beta*self.wxInterpolators[i-1][j](w[c],x[c])
@@ -2912,8 +2917,8 @@
         if _isscalar(x):
             y_pos = max(min(np.searchsorted(self.y_list,y),self.y_n-1),1)
             z_pos = max(min(np.searchsorted(self.z_list,z),self.z_n-1),1)
-            alpha = (y - self.y_list[y_pos-1])/(self.y_list[y_pos] - self.y_list[y_pos-1])
-            beta = (z - self.z_list[z_pos-1])/(self.z_list[z_pos] - self.z_list[z_pos-1])
+            alpha = old_div((y - self.y_list[y_pos-1]),(self.y_list[y_pos] - self.y_list[y_pos-1]))
+            beta = old_div((z - self.z_list[z_pos-1]),(self.z_list[z_pos] - self.z_list[z_pos-1]))
             dfdw = ((1-alpha)*(1-beta)*self.wxInterpolators[y_pos-1][z_pos-1].derivativeX(w,x)
               + (1-alpha)*beta*self.wxInterpolators[y_pos-1][z_pos].derivativeX(w,x)
               + alpha*(1-beta)*self.wxInterpolators[y_pos][z_pos-1].derivativeX(w,x)
@@ -2927,12 +2932,12 @@
             z_pos[z_pos > self.z_n-1] = self.z_n-1
             z_pos[z_pos < 1] = 1
             dfdw = np.zeros(m) + np.nan
-            for i in xrange(1,self.y_n):
-                for j in xrange(1,self.z_n):
+            for i in range(1,self.y_n):
+                for j in range(1,self.z_n):
                     c = np.logical_and(i == y_pos, j == z_pos)
                     if np.any(c):
-                        alpha = (y[c] - self.y_list[i-1])/(self.y_list[i] - self.y_list[i-1])
-                        beta = (z[c] - self.z_list[j-1])/(self.z_list[j] - self.z_list[j-1])
+                        alpha = old_div((y[c] - self.y_list[i-1]),(self.y_list[i] - self.y_list[i-1]))
+                        beta = old_div((z[c] - self.z_list[j-1]),(self.z_list[j] - self.z_list[j-1]))
                         dfdw[c] = (
                           (1-alpha)*(1-beta)*self.wxInterpolators[i-1][j-1].derivativeX(w[c],x[c])
                           + (1-alpha)*beta*self.wxInterpolators[i-1][j].derivativeX(w[c],x[c])
@@ -2952,8 +2957,8 @@
         if _isscalar(x):
             y_pos = max(min(np.searchsorted(self.y_list,y),self.y_n-1),1)
             z_pos = max(min(np.searchsorted(self.z_list,z),self.z_n-1),1)
-            alpha = (y - self.y_list[y_pos-1])/(self.y_list[y_pos] - self.y_list[y_pos-1])
-            beta = (z - self.z_list[z_pos-1])/(self.z_list[z_pos] - self.z_list[z_pos-1])
+            alpha = old_div((y - self.y_list[y_pos-1]),(self.y_list[y_pos] - self.y_list[y_pos-1]))
+            beta = old_div((z - self.z_list[z_pos-1]),(self.z_list[z_pos] - self.z_list[z_pos-1]))
             dfdx = ((1-alpha)*(1-beta)*self.wxInterpolators[y_pos-1][z_pos-1].derivativeY(w,x)
               + (1-alpha)*beta*self.wxInterpolators[y_pos-1][z_pos].derivativeY(w,x)
               + alpha*(1-beta)*self.wxInterpolators[y_pos][z_pos-1].derivativeY(w,x)
@@ -2967,12 +2972,12 @@
             z_pos[z_pos > self.z_n-1] = self.z_n-1
             z_pos[z_pos < 1] = 1
             dfdx = np.zeros(m) + np.nan
-            for i in xrange(1,self.y_n):
-                for j in xrange(1,self.z_n):
+            for i in range(1,self.y_n):
+                for j in range(1,self.z_n):
                     c = np.logical_and(i == y_pos, j == z_pos)
                     if np.any(c):
-                        alpha = (y[c] - self.y_list[i-1])/(self.y_list[i] - self.y_list[i-1])
-                        beta = (z[c] - self.z_list[j-1])/(self.z_list[j] - self.z_list[j-1])
+                        alpha = old_div((y[c] - self.y_list[i-1]),(self.y_list[i] - self.y_list[i-1]))
+                        beta = old_div((z[c] - self.z_list[j-1]),(self.z_list[j] - self.z_list[j-1]))
                         dfdx[c] = (
                           (1-alpha)*(1-beta)*self.wxInterpolators[i-1][j-1].derivativeY(w[c],x[c])
                           + (1-alpha)*beta*self.wxInterpolators[i-1][j].derivativeY(w[c],x[c])
@@ -2988,9 +2993,9 @@
         if _isscalar(x):
             y_pos = max(min(np.searchsorted(self.y_list,y),self.y_n-1),1)
             z_pos = max(min(np.searchsorted(self.z_list,z),self.z_n-1),1)
-            beta = (z - self.z_list[z_pos-1])/(self.z_list[z_pos] - self.z_list[z_pos-1])
-            dfdy = (((1-beta)*self.wxInterpolators[y_pos][z_pos-1](w,x) + beta*self.wxInterpolators[y_pos][z_pos](w,x))
-                 -  ((1-beta)*self.wxInterpolators[y_pos-1][z_pos-1](w,x) + beta*self.wxInterpolators[y_pos-1][z_pos](w,x)))/(self.y_list[y_pos] - self.y_list[y_pos-1])
+            beta = old_div((z - self.z_list[z_pos-1]),(self.z_list[z_pos] - self.z_list[z_pos-1]))
+            dfdy = old_div((((1-beta)*self.wxInterpolators[y_pos][z_pos-1](w,x) + beta*self.wxInterpolators[y_pos][z_pos](w,x))
+                 -  ((1-beta)*self.wxInterpolators[y_pos-1][z_pos-1](w,x) + beta*self.wxInterpolators[y_pos-1][z_pos](w,x))),(self.y_list[y_pos] - self.y_list[y_pos-1]))
         else:
             m = len(x)
             y_pos = np.searchsorted(self.y_list,y)
@@ -3000,13 +3005,13 @@
             z_pos[z_pos > self.z_n-1] = self.z_n-1
             z_pos[z_pos < 1] = 1
             dfdy = np.zeros(m) + np.nan
-            for i in xrange(1,self.y_n):
-                for j in xrange(1,self.z_n):
+            for i in range(1,self.y_n):
+                for j in range(1,self.z_n):
                     c = np.logical_and(i == y_pos, j == z_pos)
                     if np.any(c):
-                        beta = (z[c] - self.z_list[j-1])/(self.z_list[j] - self.z_list[j-1])
-                        dfdy[c] = (((1-beta)*self.wxInterpolators[i][j-1](w[c],x[c]) + beta*self.wxInterpolators[i][j](w[c],x[c]))
-                                -  ((1-beta)*self.wxInterpolators[i-1][j-1](w[c],x[c]) + beta*self.wxInterpolators[i-1][j](w[c],x[c])))/(self.y_list[i] - self.y_list[i-1])
+                        beta = old_div((z[c] - self.z_list[j-1]),(self.z_list[j] - self.z_list[j-1]))
+                        dfdy[c] = old_div((((1-beta)*self.wxInterpolators[i][j-1](w[c],x[c]) + beta*self.wxInterpolators[i][j](w[c],x[c]))
+                                -  ((1-beta)*self.wxInterpolators[i-1][j-1](w[c],x[c]) + beta*self.wxInterpolators[i-1][j](w[c],x[c]))),(self.y_list[i] - self.y_list[i-1]))
         return dfdy
 
     def _derZ(self,w,x,y,z):
@@ -3017,9 +3022,9 @@
         if _isscalar(x):
             y_pos = max(min(np.searchsorted(self.y_list,y),self.y_n-1),1)
             z_pos = max(min(np.searchsorted(self.z_list,z),self.z_n-1),1)
-            alpha = (y - self.y_list[y_pos-1])/(self.y_list[y_pos] - self.y_list[y_pos-1])
-            dfdz = (((1-alpha)*self.wxInterpolators[y_pos-1][z_pos](w,x) + alpha*self.wxInterpolators[y_pos][z_pos](w,x))
-                 -  ((1-alpha)*self.wxInterpolators[y_pos-1][z_pos-1](w,x) + alpha*self.wxInterpolators[y_pos][z_pos-1](w,x)))/(self.z_list[z_pos] - self.z_list[z_pos-1])
+            alpha = old_div((y - self.y_list[y_pos-1]),(self.y_list[y_pos] - self.y_list[y_pos-1]))
+            dfdz = old_div((((1-alpha)*self.wxInterpolators[y_pos-1][z_pos](w,x) + alpha*self.wxInterpolators[y_pos][z_pos](w,x))
+                 -  ((1-alpha)*self.wxInterpolators[y_pos-1][z_pos-1](w,x) + alpha*self.wxInterpolators[y_pos][z_pos-1](w,x))),(self.z_list[z_pos] - self.z_list[z_pos-1]))
         else:
             m = len(x)
             y_pos = np.searchsorted(self.y_list,y)
@@ -3029,13 +3034,13 @@
             z_pos[z_pos > self.z_n-1] = self.z_n-1
             z_pos[z_pos < 1] = 1
             dfdz = np.zeros(m) + np.nan
-            for i in xrange(1,self.y_n):
-                for j in xrange(1,self.z_n):
+            for i in range(1,self.y_n):
+                for j in range(1,self.z_n):
                     c = np.logical_and(i == y_pos, j == z_pos)
                     if np.any(c):
-                        alpha = (y[c] - self.y_list[i-1])/(self.y_list[i] - self.y_list[i-1])
-                        dfdz[c] = (((1-alpha)*self.wxInterpolators[i-1][j](w[c],x[c]) + alpha*self.wxInterpolators[i][j](w[c],x[c]))
-                                -  ((1-alpha)*self.wxInterpolators[i-1][j-1](w[c],x[c]) + alpha*self.wxInterpolators[i][j-1](w[c],x[c])))/(self.z_list[j] - self.z_list[j-1])
+                        alpha = old_div((y[c] - self.y_list[i-1]),(self.y_list[i] - self.y_list[i-1]))
+                        dfdz[c] = old_div((((1-alpha)*self.wxInterpolators[i-1][j](w[c],x[c]) + alpha*self.wxInterpolators[i][j](w[c],x[c]))
+                                -  ((1-alpha)*self.wxInterpolators[i-1][j-1](w[c],x[c]) + alpha*self.wxInterpolators[i][j-1](w[c],x[c]))),(self.z_list[j] - self.z_list[j-1]))
         return dfdz
 
 
@@ -3235,27 +3240,27 @@
         g = (yC-yA)
         h = (yA-yB-yC+yD)
         denom = (d*g-h*c)
-        mu = (h*b-d*f)/denom
-        tau = (h*(a-x) - d*(e-y))/denom
+        mu = old_div((h*b-d*f),denom)
+        tau = old_div((h*(a-x) - d*(e-y)),denom)
         zeta = a - x + c*tau
         eta = b + c*mu + d*tau
         theta = d*mu
-        alpha = (-eta + polarity*np.sqrt(eta**2.0 - 4.0*zeta*theta))/(2.0*theta)
+        alpha = old_div((-eta + polarity*np.sqrt(eta**2.0 - 4.0*zeta*theta)),(2.0*theta))
         beta = mu*alpha + tau
 
         # Alternate method if there are sectors that are "too regular"
         z = np.logical_or(np.isnan(alpha),np.isnan(beta))   # These points weren't able to identify coordinates
         if np.any(z):
-            these = np.isclose(f/b,(yD-yC)/(xD-xC)) # iso-beta lines have equal slope
+            these = np.isclose(old_div(f,b),old_div((yD-yC),(xD-xC))) # iso-beta lines have equal slope
             if np.any(these):
-                kappa     = f[these]/b[these]
+                kappa     = old_div(f[these],b[these])
                 int_bot   = yA[these] - kappa*xA[these]
                 int_top   = yC[these] - kappa*xC[these]
                 int_these = y[these] - kappa*x[these]
-                beta_temp = (int_these-int_bot)/(int_top-int_bot)
+                beta_temp = old_div((int_these-int_bot),(int_top-int_bot))
                 x_left    = beta_temp*xC[these] + (1.0-beta_temp)*xA[these]
                 x_right   = beta_temp*xD[these] + (1.0-beta_temp)*xB[these]
-                alpha_temp= (x[these]-x_left)/(x_right-x_left)
+                alpha_temp= old_div((x[these]-x_left),(x_right-x_left))
                 beta[these]  = beta_temp
                 alpha[these] = alpha_temp
 
@@ -3309,8 +3314,8 @@
 
         # Invert the delta translation matrix into x,y --> alpha,beta
         det = alpha_x*beta_y - beta_x*alpha_y
-        x_alpha = beta_y/det
-        x_beta  = -alpha_y/det
+        x_alpha = old_div(beta_y,det)
+        x_beta  = old_div(-alpha_y,det)
         #y_alpha = -beta_x/det
         #y_beta  = alpha_x/det
 
@@ -3354,8 +3359,8 @@
         det = alpha_x*beta_y - beta_x*alpha_y
         #x_alpha = beta_y/det
         #x_beta  = -alpha_y/det
-        y_alpha = -beta_x/det
-        y_beta  = alpha_x/det
+        y_alpha = old_div(-beta_x,det)
+        y_beta  = old_div(alpha_x,det)
 
         # Calculate the derivative of f w.r.t. alpha and beta
         dfda = (1-beta)*(fB-fA) + beta*(fD-fC)
@@ -3380,7 +3385,7 @@
     if False:
         x = np.linspace(1,20,39)
         y = np.log(x)
-        dydx = 1.0/x
+        dydx = old_div(1.0,x)
         f = CubicInterp(x,y,dydx)
         x_test = np.linspace(0,30,200)
         y_test = f(x_test)
@@ -3406,16 +3411,16 @@
 
         rand_x = RNG.rand(100)*5.0
         rand_y = RNG.rand(100)*5.0
-        z = (f(rand_x,rand_y) - g(rand_x,rand_y))/f(rand_x,rand_y)
-        q = (dfdx(rand_x,rand_y) - g.derivativeX(rand_x,rand_y))/dfdx(rand_x,rand_y)
-        r = (dfdy(rand_x,rand_y) - g.derivativeY(rand_x,rand_y))/dfdy(rand_x,rand_y)
+        z = old_div((f(rand_x,rand_y) - g(rand_x,rand_y)),f(rand_x,rand_y))
+        q = old_div((dfdx(rand_x,rand_y) - g.derivativeX(rand_x,rand_y)),dfdx(rand_x,rand_y))
+        r = old_div((dfdy(rand_x,rand_y) - g.derivativeY(rand_x,rand_y)),dfdy(rand_x,rand_y))
         #print(z)
         #print(q)
         #print(r)
 
-        z = (f(rand_x,rand_y) - g(rand_x,rand_y))/f(rand_x,rand_y)
-        q = (dfdx(rand_x,rand_y) - g.derivativeX(rand_x,rand_y))/dfdx(rand_x,rand_y)
-        r = (dfdy(rand_x,rand_y) - g.derivativeY(rand_x,rand_y))/dfdy(rand_x,rand_y)
+        z = old_div((f(rand_x,rand_y) - g(rand_x,rand_y)),f(rand_x,rand_y))
+        q = old_div((dfdx(rand_x,rand_y) - g.derivativeX(rand_x,rand_y)),dfdx(rand_x,rand_y))
+        r = old_div((dfdy(rand_x,rand_y) - g.derivativeY(rand_x,rand_y)),dfdy(rand_x,rand_y))
         print(z)
         #print(q)
         #print(r)
@@ -3442,10 +3447,10 @@
         rand_x = RNG.rand(1000)*5.0
         rand_y = RNG.rand(1000)*5.0
         rand_z = RNG.rand(1000)*5.0
-        z = (f(rand_x,rand_y,rand_z) - g(rand_x,rand_y,rand_z))/f(rand_x,rand_y,rand_z)
-        q = (dfdx(rand_x,rand_y,rand_z) - g.derivativeX(rand_x,rand_y,rand_z))/dfdx(rand_x,rand_y,rand_z)
-        r = (dfdy(rand_x,rand_y,rand_z) - g.derivativeY(rand_x,rand_y,rand_z))/dfdy(rand_x,rand_y,rand_z)
-        p = (dfdz(rand_x,rand_y,rand_z) - g.derivativeZ(rand_x,rand_y,rand_z))/dfdz(rand_x,rand_y,rand_z)
+        z = old_div((f(rand_x,rand_y,rand_z) - g(rand_x,rand_y,rand_z)),f(rand_x,rand_y,rand_z))
+        q = old_div((dfdx(rand_x,rand_y,rand_z) - g.derivativeX(rand_x,rand_y,rand_z)),dfdx(rand_x,rand_y,rand_z))
+        r = old_div((dfdy(rand_x,rand_y,rand_z) - g.derivativeY(rand_x,rand_y,rand_z)),dfdy(rand_x,rand_y,rand_z))
+        p = old_div((dfdz(rand_x,rand_y,rand_z) - g.derivativeZ(rand_x,rand_y,rand_z)),dfdz(rand_x,rand_y,rand_z))
         z.sort()
 
 
@@ -3479,11 +3484,11 @@
         rand_y = RNG.rand(N)*5.0
         rand_z = RNG.rand(N)*5.0
         t_start = clock()
-        z = (f(rand_w,rand_x,rand_y,rand_z) - g(rand_w,rand_x,rand_y,rand_z))/f(rand_w,rand_x,rand_y,rand_z)
-        q = (dfdw(rand_w,rand_x,rand_y,rand_z) - g.derivativeW(rand_w,rand_x,rand_y,rand_z))/dfdw(rand_w,rand_x,rand_y,rand_z)
-        r = (dfdx(rand_w,rand_x,rand_y,rand_z) - g.derivativeX(rand_w,rand_x,rand_y,rand_z))/dfdx(rand_w,rand_x,rand_y,rand_z)
-        p = (dfdy(rand_w,rand_x,rand_y,rand_z) - g.derivativeY(rand_w,rand_x,rand_y,rand_z))/dfdy(rand_w,rand_x,rand_y,rand_z)
-        s = (dfdz(rand_w,rand_x,rand_y,rand_z) - g.derivativeZ(rand_w,rand_x,rand_y,rand_z))/dfdz(rand_w,rand_x,rand_y,rand_z)
+        z = old_div((f(rand_w,rand_x,rand_y,rand_z) - g(rand_w,rand_x,rand_y,rand_z)),f(rand_w,rand_x,rand_y,rand_z))
+        q = old_div((dfdw(rand_w,rand_x,rand_y,rand_z) - g.derivativeW(rand_w,rand_x,rand_y,rand_z)),dfdw(rand_w,rand_x,rand_y,rand_z))
+        r = old_div((dfdx(rand_w,rand_x,rand_y,rand_z) - g.derivativeX(rand_w,rand_x,rand_y,rand_z)),dfdx(rand_w,rand_x,rand_y,rand_z))
+        p = old_div((dfdy(rand_w,rand_x,rand_y,rand_z) - g.derivativeY(rand_w,rand_x,rand_y,rand_z)),dfdy(rand_w,rand_x,rand_y,rand_z))
+        s = old_div((dfdz(rand_w,rand_x,rand_y,rand_z) - g.derivativeZ(rand_w,rand_x,rand_y,rand_z)),dfdz(rand_w,rand_x,rand_y,rand_z))
         t_end = clock()
 
         z.sort()
@@ -3502,8 +3507,8 @@
 
         rand_x = RNG.rand(100)*5.0
         rand_y = RNG.rand(100)*5.0
-        z = (f(rand_x,rand_y) - g(rand_x,rand_y))/f(rand_x,rand_y)
-        q = (f(x_temp,y_temp) - g(x_temp,y_temp))/f(x_temp,y_temp)
+        z = old_div((f(rand_x,rand_y) - g(rand_x,rand_y)),f(rand_x,rand_y))
+        q = old_div((f(x_temp,y_temp) - g(x_temp,y_temp)),f(x_temp,y_temp))
         #print(z)
         #print(q)
 
@@ -3523,10 +3528,10 @@
         rand_x = RNG.rand(1000)*5.0
         rand_y = RNG.rand(1000)*5.0
         rand_z = RNG.rand(1000)*5.0
-        z = (f(rand_x,rand_y,rand_z) - g(rand_x,rand_y,rand_z))/f(rand_x,rand_y,rand_z)
-        q = (dfdx(rand_x,rand_y,rand_z) - g.derivativeX(rand_x,rand_y,rand_z))/dfdx(rand_x,rand_y,rand_z)
-        r = (dfdy(rand_x,rand_y,rand_z) - g.derivativeY(rand_x,rand_y,rand_z))/dfdy(rand_x,rand_y,rand_z)
-        p = (dfdz(rand_x,rand_y,rand_z) - g.derivativeZ(rand_x,rand_y,rand_z))/dfdz(rand_x,rand_y,rand_z)
+        z = old_div((f(rand_x,rand_y,rand_z) - g(rand_x,rand_y,rand_z)),f(rand_x,rand_y,rand_z))
+        q = old_div((dfdx(rand_x,rand_y,rand_z) - g.derivativeX(rand_x,rand_y,rand_z)),dfdx(rand_x,rand_y,rand_z))
+        r = old_div((dfdy(rand_x,rand_y,rand_z) - g.derivativeY(rand_x,rand_y,rand_z)),dfdy(rand_x,rand_y,rand_z))
+        p = old_div((dfdz(rand_x,rand_y,rand_z) - g.derivativeZ(rand_x,rand_y,rand_z)),dfdz(rand_x,rand_y,rand_z))
         p.sort()
         plt.plot(p)
 
@@ -3552,7 +3557,7 @@
         rand_y = RNG.rand(N)*5.0
         rand_z = RNG.rand(N)*5.0
         t_start = clock()
-        z = (f(rand_w,rand_x,rand_y,rand_z) - g(rand_w,rand_x,rand_y,rand_z))/f(rand_w,rand_x,rand_y,rand_z)
+        z = old_div((f(rand_w,rand_x,rand_y,rand_z) - g(rand_w,rand_x,rand_y,rand_z)),f(rand_w,rand_x,rand_y,rand_z))
         t_end = clock()
         #print(z)
         print(t_end-t_start)
@@ -3574,9 +3579,9 @@
         rand_x = RNG.rand(1000)*5.0
         rand_y = RNG.rand(1000)*5.0
         t_start = clock()
-        z = (f(rand_x,rand_y) - g(rand_x,rand_y))/f(rand_x,rand_y)
-        q = (dfdx(rand_x,rand_y) - g.derivativeX(rand_x,rand_y))/dfdx(rand_x,rand_y)
-        r = (dfdy(rand_x,rand_y) - g.derivativeY(rand_x,rand_y))/dfdy(rand_x,rand_y)
+        z = old_div((f(rand_x,rand_y) - g(rand_x,rand_y)),f(rand_x,rand_y))
+        q = old_div((dfdx(rand_x,rand_y) - g.derivativeX(rand_x,rand_y)),dfdx(rand_x,rand_y))
+        r = old_div((dfdy(rand_x,rand_y) - g.derivativeY(rand_x,rand_y)),dfdy(rand_x,rand_y))
         t_end = clock()
         z.sort()
         q.sort()
@@ -3609,8 +3614,8 @@
         rand_x = RNG.rand(N)*5.0
         rand_y = RNG.rand(N)*5.0
         rand_z = RNG.rand(N)*5.0
-        z = (f(rand_x,rand_y,rand_z) - g(rand_x,rand_y,rand_z))/f(rand_x,rand_y,rand_z)
-        p = (dfdz(rand_x,rand_y,rand_z) - g.derivativeZ(rand_x,rand_y,rand_z))/dfdz(rand_x,rand_y,rand_z)
+        z = old_div((f(rand_x,rand_y,rand_z) - g(rand_x,rand_y,rand_z)),f(rand_x,rand_y,rand_z))
+        p = old_div((dfdz(rand_x,rand_y,rand_z) - g.derivativeZ(rand_x,rand_y,rand_z)),dfdz(rand_x,rand_y,rand_z))
         p.sort()
         plt.plot(p)
 
@@ -3648,7 +3653,7 @@
         rand_z = RNG.rand(N)*5.0
 
         t_start = clock()
-        z = (f(rand_w,rand_x,rand_y,rand_z) - g(rand_w,rand_x,rand_y,rand_z))/f(rand_w,rand_x,rand_y,rand_z)
+        z = old_div((f(rand_w,rand_x,rand_y,rand_z) - g(rand_w,rand_x,rand_y,rand_z)),f(rand_w,rand_x,rand_y,rand_z))
         t_end = clock()
         z.sort()
         print(z)
