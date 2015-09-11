# Documentation of TopTreeAnalysisBase classes

## MultiSamplePlot

**Disclaimer: wiki under construction**

Below you can find a brief explanation of the basic use the MultiSamplePlot class in a TopTree analysis macro.

_Create a map of MultiSamplePlot objects and define an MSPlot given a vector of Dataset objects, for example read from an xml file_

     map<string,MultiSamplePlot*> MSPlot;
     string xmlFileName = "config/Run2SingleLepton_samples.xml";
     TTreeLoader treeLoader;
     vector < Dataset* > datasets;
     treeLoader.LoadDatasets (datasets, xmlfile);
     MSPlot["MS_MET_mu"] = new MultiSamplePlot(datasets,"MET", 30, 0, 300, "Missing transverse energy (GeV)");

_The constructor syntax is similar to a standard TH1F; here "MET" is the name of the MSPlot, and "Missing transverse energy (GeV)" the title that will be displayed on the x axis. The numbers in between represent the number of bins and the range on the x axis._