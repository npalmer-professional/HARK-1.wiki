Using these two commands to futurize, as it will just spit out the text itself:

    # First command: look at the suggested changes; if reasonable run second command
    futurize filename.py >> ~/workspace/HARK-1.wiki/futurize_notes_round_2.md
    # Second command: same as above but with "-w" (write to file) to actually implement changes 
    futurize -w filename.py >> ~/workspace/HARK-1.wiki/futurize_notes_round_2.md


Note: something new which i did not encounter previously is the need for relative vs absolute imports. See the first examples below. 

I think the way to test this is to run all of this, then see if I can run a script anywhere. Hmmmm. 

Important reading:

- https://docs.python.org/3/tutorial/modules.html#intra-package-references
- short explain: https://stackoverflow.com/questions/12172791/changes-in-import-statement-python3
- many references and notes: https://chrisyeh96.github.io/2017/08/08/definitive-guide-python-imports.html
    - in particular: https://chrisyeh96.github.io/2017/08/08/definitive-guide-python-imports.html#absolute-vs-relative-import

- also note: 

Output from futurize:
=====================

RefactoringTool: No changes to ./HARK/estimation.py



--- ./HARK/interpolation.py	(original)
+++ ./HARK/interpolation.py	(refactored)
@@ -7,9 +7,10 @@
 distance method from HARKobject.
 '''
 from __future__ import division, print_function
+from __future__ import absolute_import
 from builtins import range
 import numpy as np
-from core import HARKobject
+from .core import HARKobject
 from copy import deepcopy
 
 def _isscalar(x):
--- ./HARK/interpolation.py	(original)
+++ ./HARK/interpolation.py	(refactored)
@@ -7,9 +7,10 @@
 distance method from HARKobject.
 '''
 from __future__ import division, print_function
+from __future__ import absolute_import
 from builtins import range
 import numpy as np
-from core import HARKobject
+from .core import HARKobject
 from copy import deepcopy
 
 def _isscalar(x):
 
 
--- ./HARK/__init__.py	(original)
+++ ./HARK/__init__.py	(refactored)
@@ -1 +1,2 @@
-from core import *
+from __future__ import absolute_import
+from .core import *
--- ./HARK/__init__.py	(original)
+++ ./HARK/__init__.py	(refactored)
@@ -1 +1,2 @@
-from core import *
+from __future__ import absolute_import
+from .core import *
--- ./HARK/core.py	(original)
+++ ./HARK/core.py	(refactored)
@@ -6,12 +6,17 @@
 model adds an additional layer, endogenizing some of the inputs to the micro
 problem by finding a general equilibrium dynamic rule.
 '''
-
-from utilities import getArgNames, NullFunc
+from __future__ import print_function
+from __future__ import absolute_import
+
+from builtins import str
+from builtins import range
+from builtins import object
+from .utilities import getArgNames, NullFunc
 from copy import copy, deepcopy
 import numpy as np
 from time import clock
-from parallel import multiThreadCommands
+from .parallel import multiThreadCommands
 
 def distanceMetric(thing_A,thing_B):
     '''
--- ./HARK/core.py	(original)
+++ ./HARK/core.py	(refactored)
@@ -6,12 +6,17 @@
 model adds an additional layer, endogenizing some of the inputs to the micro
 problem by finding a general equilibrium dynamic rule.
 '''
-
-from utilities import getArgNames, NullFunc
+from __future__ import print_function
+from __future__ import absolute_import
+
+from builtins import str
+from builtins import range
+from builtins import object
+from .utilities import getArgNames, NullFunc
 from copy import copy, deepcopy
 import numpy as np
 from time import clock
-from parallel import multiThreadCommands
+from .parallel import multiThreadCommands
 
 def distanceMetric(thing_A,thing_B):
     '''
--- ./HARK/utilities.py	(original)
+++ ./HARK/utilities.py	(refactored)
@@ -5,6 +5,10 @@
 '''
 
 from __future__ import division     # Import Python 3.x division function
+from __future__ import print_function
+from builtins import str
+from builtins import range
+from builtins import object
 import functools
 import warnings
 import numpy as np                  # Python's numeric library, abbreviated "np"
@@ -75,7 +79,7 @@
     return argNames
 
 
-class NullFunc():
+class NullFunc(object):
     '''
     A trivial class that acts as a placeholder "do nothing" function.
     '''


--- ./HARK/parallel.py	(original)
+++ ./HARK/parallel.py	(refactored)
@@ -4,6 +4,9 @@
 a command prompt.
 '''
 from __future__ import print_function, division
+from builtins import zip
+from builtins import str
+from builtins import range
 import multiprocessing
 import numpy as np
 from time import clock
@@ -19,9 +22,9 @@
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
@@ -228,7 +231,7 @@
             print('Resuming search after ' + str(iters) + ' iterations and ' + str(evals) + ' function evaluations.')
 
     # Initialize some inputs for the multithreader
-    j_list = range(N-P,N)
+    j_list = list(range(N-P,N))
     opt_params= [r_param,c_param,e_param]
 
     # Run the Nelder-Mead algorithm until a terminal condition is met
@@ -361,15 +364,15 @@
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
--- ./HARK/parallel.py	(original)
+++ ./HARK/parallel.py	(refactored)
@@ -4,6 +4,9 @@
 a command prompt.
 '''
 from __future__ import print_function, division
+from builtins import zip
+from builtins import str
+from builtins import range
 import multiprocessing
 import numpy as np
 from time import clock
@@ -19,9 +22,9 @@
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
@@ -228,7 +231,7 @@
             print('Resuming search after ' + str(iters) + ' iterations and ' + str(evals) + ' function evaluations.')
 
     # Initialize some inputs for the multithreader
-    j_list = range(N-P,N)
+    j_list = list(range(N-P,N))
     opt_params= [r_param,c_param,e_param]
 
     # Run the Nelder-Mead algorithm until a terminal condition is met
@@ -361,15 +364,15 @@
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

--- ./HARK/ConsumptionSaving/ConsIndShockModel.py	(original)
+++ ./HARK/ConsumptionSaving/ConsIndShockModel.py	(refactored)
@@ -13,6 +13,11 @@
 See HARK documentation for mathematical descriptions of the models being solved.
 '''
 from __future__ import division
+from __future__ import print_function
+from __future__ import absolute_import
+from builtins import str
+from builtins import range
+from builtins import object
 from copy import copy, deepcopy
 import numpy as np
 from scipy.optimize import newton
@@ -1693,29 +1698,29 @@
         #Evaluate and report on the return impatience condition
         RIC=(self.LivPrb[0]*(self.Rfree*self.DiscFac)**(1/self.CRRA))/self.Rfree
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
         AIC=self.LivPrb[0]*(self.Rfree*self.DiscFac)**(1/self.CRRA)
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
         FHWC=self.PermGroFac[0]/self.Rfree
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
@@ -2021,29 +2026,29 @@
         #Evaluate and report on the growth impatience condition
         GIC=(self.LivPrb[0]*exp_psi_inv*(self.Rfree*self.DiscFac)**(1/self.CRRA))/self.PermGroFac[0]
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
         WRIC=(self.LivPrb[0]*(self.UnempPrb**(1/self.CRRA))*(self.Rfree*self.DiscFac)**(1/self.CRRA))/self.Rfree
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
@@ -2382,8 +2387,8 @@
     elif grid_type == "exp_mult":
         aXtraGrid = makeGridExpMult(ming=aXtraMin, maxg=aXtraMax, ng=aXtraCount, timestonest=exp_nest)
     else:
-        raise Exception, "grid_type not recognized in __init__." + \
-                         "Please ensure grid_type is 'linear' or 'exp_mult'"
+        raise Exception("grid_type not recognized in __init__." + \
+                         "Please ensure grid_type is 'linear' or 'exp_mult'")
 
     # Add in additional points for the grid:
     for a in aXtraExtra:
@@ -2397,7 +2402,7 @@
 ####################################################################################################
 
 if __name__ == '__main__':
-    import ConsumerParameters as Params
+    from . import ConsumerParameters as Params
     from HARK.utilities import plotFuncsDer, plotFuncs
     from time import clock
     mystr = lambda number : "{:.4f}".format(number)
--- ./HARK/ConsumptionSaving/ConsIndShockModel.py	(original)
+++ ./HARK/ConsumptionSaving/ConsIndShockModel.py	(refactored)
@@ -13,6 +13,11 @@
 See HARK documentation for mathematical descriptions of the models being solved.
 '''
 from __future__ import division
+from __future__ import print_function
+from __future__ import absolute_import
+from builtins import str
+from builtins import range
+from builtins import object
 from copy import copy, deepcopy
 import numpy as np
 from scipy.optimize import newton
@@ -1693,29 +1698,29 @@
         #Evaluate and report on the return impatience condition
         RIC=(self.LivPrb[0]*(self.Rfree*self.DiscFac)**(1/self.CRRA))/self.Rfree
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
         AIC=self.LivPrb[0]*(self.Rfree*self.DiscFac)**(1/self.CRRA)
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
         FHWC=self.PermGroFac[0]/self.Rfree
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
@@ -2021,29 +2026,29 @@
         #Evaluate and report on the growth impatience condition
         GIC=(self.LivPrb[0]*exp_psi_inv*(self.Rfree*self.DiscFac)**(1/self.CRRA))/self.PermGroFac[0]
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
         WRIC=(self.LivPrb[0]*(self.UnempPrb**(1/self.CRRA))*(self.Rfree*self.DiscFac)**(1/self.CRRA))/self.Rfree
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
@@ -2382,8 +2387,8 @@
     elif grid_type == "exp_mult":
         aXtraGrid = makeGridExpMult(ming=aXtraMin, maxg=aXtraMax, ng=aXtraCount, timestonest=exp_nest)
     else:
-        raise Exception, "grid_type not recognized in __init__." + \
-                         "Please ensure grid_type is 'linear' or 'exp_mult'"
+        raise Exception("grid_type not recognized in __init__." + \
+                         "Please ensure grid_type is 'linear' or 'exp_mult'")
 
     # Add in additional points for the grid:
     for a in aXtraExtra:
@@ -2397,7 +2402,7 @@
 ####################################################################################################
 
 if __name__ == '__main__':
-    import ConsumerParameters as Params
+    from . import ConsumerParameters as Params
     from HARK.utilities import plotFuncsDer, plotFuncs
     from time import clock
     mystr = lambda number : "{:.4f}".format(number)


--- ./HARK/ConsumptionSaving/ConsAggShockModel.py	(original)
+++ ./HARK/ConsumptionSaving/ConsAggShockModel.py	(refactored)
@@ -5,6 +5,9 @@
 used for solving "macroeconomic" models with aggregate shocks.
 '''
 from __future__ import division, print_function
+from __future__ import absolute_import
+from builtins import str
+from builtins import range
 import numpy as np
 import scipy.stats as stats
 from HARK.interpolation import LinearInterp, LinearInterpOnInterp1D, ConstantFunction, IdentityFunction,\
@@ -13,7 +16,7 @@
                            CRRAutility_invP, CRRAutility_inv, combineIndepDstns,\
                            approxMeanOneLognormal
 from HARK.simulation import drawDiscrete, drawUniform
-from ConsIndShockModel import ConsumerSolution, IndShockConsumerType
+from .ConsIndShockModel import ConsumerSolution, IndShockConsumerType
 from HARK import HARKobject, Market, AgentType
 from copy import deepcopy
 import matplotlib.pyplot as plt
@@ -1750,7 +1753,7 @@
 ###############################################################################
 
 def demo():
-    import ConsumerParameters as Params
+    from . import ConsumerParameters as Params
     from time import clock
     from HARK.utilities import plotFuncs
     mystr = lambda number : "{:.4f}".format(number)
--- ./HARK/ConsumptionSaving/ConsAggShockModel.py	(original)
+++ ./HARK/ConsumptionSaving/ConsAggShockModel.py	(refactored)
@@ -5,6 +5,9 @@
 used for solving "macroeconomic" models with aggregate shocks.
 '''
 from __future__ import division, print_function
+from __future__ import absolute_import
+from builtins import str
+from builtins import range
 import numpy as np
 import scipy.stats as stats
 from HARK.interpolation import LinearInterp, LinearInterpOnInterp1D, ConstantFunction, IdentityFunction,\
@@ -13,7 +16,7 @@
                            CRRAutility_invP, CRRAutility_inv, combineIndepDstns,\
                            approxMeanOneLognormal
 from HARK.simulation import drawDiscrete, drawUniform
-from ConsIndShockModel import ConsumerSolution, IndShockConsumerType
+from .ConsIndShockModel import ConsumerSolution, IndShockConsumerType
 from HARK import HARKobject, Market, AgentType
 from copy import deepcopy
 import matplotlib.pyplot as plt
@@ -1750,7 +1753,7 @@
 ###############################################################################
 
 def demo():
-    import ConsumerParameters as Params
+    from . import ConsumerParameters as Params
     from time import clock
     from HARK.utilities import plotFuncs
     mystr = lambda number : "{:.4f}".format(number)
