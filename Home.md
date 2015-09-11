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

_The MultiSamplePlot constructor syntax is similar to a standard TH1F; here "MET" is the name of the MSPlot, and "Missing transverse energy (GeV)" the title that will be displayed on the x axis. The numbers in between represent the number of bins and the range on the x axis._

_The MSPlot should be filled inside a loop over the datasets, and a loop over the events of the current dataset_

     MSPlot["MET"]->Fill(mets[0]->Et(), datasets[d], true, Luminosity*scaleFactor);

_For MC datasets, one should be careful that the Luminosity is specified in the same units as the 'equivalent luminosity' specified in the Dataset object via the xml file 'EqLumi' element. The equivalent luminosity is defined as the number of events of the toptree without prerselection divided by the cross section._
