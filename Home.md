# AnaTreesGBDTprotons



AnaTreesGBDTprotons is a c++/python package for running **Gradient Boosted Decision Tree** classification of protons tracks on pandoraNu tracks from &mu;BooNE, and it flows as follows:
1. Grab &mu;BooNE **AnalysisTree** information.
2. Extract the physical observables and pour them both into an analysis TTree and into an output CSV file.
3. Use python BDT packages to run GBDT on the resulting CSV and score the tracks according to their consistency with a proton.
4. Plot the resulting best tracks according to some chosen score into a CSV output file to be later used for proton studies, and ROIs for CNN training 