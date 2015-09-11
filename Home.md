# Documentation of TopTreeAnalysisBase classes

## MultiSamplePlot

**Disclaimer: wiki under construction**

### Using the class in a TopTree analysis macro

Create a map of MultiSamplePlot objects and define an MSPlot given a vector of Dataset objects, for example read from an xml file:

     map<string,MultiSamplePlot*> MSPlot;
     string xmlFileName = "config/Run2SingleLepton_samples.xml";
     TTreeLoader treeLoader;
     vector < Dataset* > datasets;
     treeLoader.LoadDatasets (datasets, xmlfile);
     MSPlot["MS_MET_mu"] = new MultiSamplePlot(datasets,"MET", 30, 0, 300, "Missing transverse energy (GeV)");

The MultiSamplePlot constructor syntax is similar to a standard TH1F; here "MET" is the name of the MSPlot, and "Missing transverse energy (GeV)" the title that will be displayed on the x axis. The numbers in between represent the number of bins and the range on the x axis. (Note that there is also an MSPlot constructor which take vectors of histograms as input, which is useful when your input is just histograms from an earlier run and you are not looping over events.) Check the MultiSamplePlot.h header to see how one can specify the y axis label and some additional text you want to display on the canvas. 

The MSPlot as constructed above should be filled inside a loop over the datasets, and a loop over the events of the current dataset

     MSPlot["MET"]->Fill(mets[0]->Et(), datasets[d], true, Luminosity*scaleFactor);

For MC datasets, one should be careful that for proper scaling of the sample, the Luminosity should be specified in the same units as the equivalent luminosity 'EqLumi' specified in the Dataset object via the xml file 'EqLumi' element. The equivalent luminosity is defined as the number of events of the toptree without prerselection divided by the cross section and has to be put in by hand by the user. Note that like this, the 'xsection' specified in the xml file is _not_ used directly in the scaling of samples!

At the end of your macro, you can 'draw' and 'write' your MultiSamplePlots map like

    for(map<string,MultiSamplePlot*>::const_iterator it = MSPlot.begin(); it != MSPlot.end(); it++)
    {
        MultiSamplePlot *temp = it->second;
        string name = it->first;
        temp->showNumberEntries(showEntriesLegend);
        temp->setPreliminary(setCMSPrelim);
        if(!runonData) temp->setDataLumi(Luminosity); //in order to set the data luminosity text even if you don't run on data...				
        temp->setErrorBandFile(errorbandfile,dosystfile);
        temp->Draw(name,RatioType, addRatioErrorBand, addErrorBand, ErrorBandAroundTotalInput, scaleNPSignal); 				
        temp->Write(fout, name, savePNG, outputDirectory, "png");
    }
    
Writing like this means the MultiSamplePlot style is configured with some booleans that you can specify in the beginning of your macro:

    //MultiSamplePlot options
    bool showEntriesLegend = false; //to show number of (weighted) events of the samples in the legend
    bool setCMSPrelim = false; //if true, will display "CMS Preliminary", otherwise "CMS"
    int RatioType = 0; //0: no ratio plot, 1: ratio = data/MC, 2: ratio = (data-MC)/MC
    bool addErrorBand = false; //display an error band around the stacked SM MC on the main canvas
    bool addRatioErrorBand = false; //display an error band on the ratio plot below the main canvas
    bool ErrorBandAroundTotalInput = false; //false means that the error band is displayed around the nominal that was used to calculate it, this is the usual thing to do. true means that you take this error band and put it around the total SM MC that you happen to run on now (can be e.g. the nominal but shifted with a factor, and so then the error band gets shifted along)
    string errorbandfile = "VLQSearch_ErrorBand/ErrorBandFile_15Jul15.root";  //a root file containing "error bands" to be superimposed around the stacked SM MC. This root file can be produced with e.g. the macro CreateErrorBands.cc, see dedicated section below
    bool dosystfile = false; //if false, an input errorband file will be expected where already the bands (=difference between syst shifted and nominals) are inside, like produced with e.g. the macro CreateErrorBands.cc, while if this boolean is true, an input file will be expected with systematic shifted (1 'systematic' only) distributions and the difference will be calculated inside MSPlot
    int scaleNPSignal = 20; //determines the factor with which the new physics signal samples are scaled, only on the canvas (note that the TH1F histogram in the MSPlot output root file itself!)
    bool savePNG = false; //automatically save png files of MSPlots.

### Some features of the class one has to take into account to understand what is plotted

- 'Real data' should be specified in the xml file with name starting with "Data", "data" or "DATA". This is an identifier that will be recognized in the class to display it as black dots with error bars, and superimposed to the stacked MC
- other SM MC (or data-driven estimations) can be named as you wish, and will be stacked on top of each other. The "title" in the dataset configuration in the xml file will be the one shown in the legend. Important: all samples with the exact same "title", whatever their "names", will be merged together and get one legend entry. In this way you can group for example the different single top samples into one single-top entry. Note that this merging is only done on the canvas, the histograms in the MSPlot output root file are unmerged.
- If you want to _overlay_ for example a new physics process, instead of stacking it to the SM MC, you can do so by giving the sample a "name" in the xml config starting with "NP_overlay_". If instead you want to run on new physics signal but just not display them on the canvas, you specify them with a "name" in the xml config starting with "NP_".
- the color, line style (e.g. solid or dashed) and line width to be displayed in the MSPlot is configured in the xml file by the 'color', 'ls' and 'lw' elements, respectively. Note that the line style and width are only relevant for overlayed processes (like new physics samples), as regular SM MC is drawn as a filled histogram.
- check out some extra functions (to display text on the canvas, ...) in the MultiSamplePlot.h header file
 
### Error bands

The macro CreateErrorBands.cc is an example macro to create "error bands" given nominal and systematic shapes of all processes. The produced file with error bands can be passed to the MultiSamplePlot objects in the actual analysis/plotting macro.



