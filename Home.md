# Documentation of TopTreeAnalysisBase classes

## MultiSamplePlot

**Wiki under construction**

Below is a brief explanation of the basic use the class.
_Create a map ofMultiSamplePlot objects and define an MSPlot_

     map<string,MultiSamplePlot*> MSPlot;
     MSPlot["MS_MET_mu"] = new MultiSamplePlot(datasetsMu,"MET", 30, 0, 300, "Missing transverse energy (GeV)");

_Here "MET" is the name of the MSPlot, and "Missing transverse energy (GeV)" the title that will be displayed on the x axis. Just like a TH1F, the numbers in between represent the number of bins and the range on the x axis._