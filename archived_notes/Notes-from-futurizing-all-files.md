Notes From Futurizing all Files
===============================

npalmer@Nates-IdeaPad:~/workspace/futurize_HARK-1$ futurize HARKcore.py
RefactoringTool: Skipping optional fixer: idioms
RefactoringTool: Skipping optional fixer: ws_comma
RefactoringTool: No changes to HARKcore.py
RefactoringTool: Files that need to be modified:
RefactoringTool: HARKcore.py

npalmer@Nates-IdeaPad:~/workspace/futurize_HARK-1$ futurize HARKestimation.py
RefactoringTool: Skipping optional fixer: idioms
RefactoringTool: Skipping optional fixer: ws_comma
RefactoringTool: Refactored HARKestimation.py
--- HARKestimation.py	(original)
+++ HARKestimation.py	(refactored)
@@ -5,6 +5,8 @@
 
 # The following libraries are part of the standard python distribution
 from __future__ import division                         # Use new division function
+from __future__ import print_function
+from builtins import str
 import numpy as np                                      # Numerical Python
 from time import time                                   # Used to time execution
 from copy import deepcopy                               # For replicating complex objects
RefactoringTool: Files that need to be modified:
RefactoringTool: HARKestimation.py

