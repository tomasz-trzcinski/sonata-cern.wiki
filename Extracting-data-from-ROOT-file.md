To work with *.root files ROOT environment is needed. Assuming you have it installed already you can run command "new TBrowser" in ROOT to open graphical interface which allows you to browse those files easily. Double-clicking on a file containing *.root data show list of its content. Using that we can easily inspect all histograms that are contained inside this file.

Quick extracting of numerical data of given histogram is really simple but imperfect. We just right-click on a histogram name inside TBRowser and choose option "SaveAs" on the bottom of the list and after choosing a name for a new file ( leave options blank ), ROOT will create a macro for us to draw that histogram. If we inspect this macro further, we can see that first part of that macro consists of inserting numerical values into histogram, from which we can easily extract interesting us data.

Better method for extracting this data is to create your own function to do this. First we need to know the name of a histogram we want to extract and its type. To peek inside *.root file object TFile should be used. Use:   
`TFile *file = new TFile( "file_name.root" ); `  
`file.ls();`  
inside ROOT to load given *.root file and list its content. Example output:   
`root [8] file.ls()`  
`TFile**		hists.combined.1.1467912352.root	`  
 `TFile*		hists.combined.1.1467912352.root	`  
  `KEY: TH2F	EMCTRQA_histFastORL0Amp;1	L0 amplitudes`  
  `KEY: TH2F	EMCTRQA_histAmpEdgePosEMCGALOnline;1	Integrated amplitude EMCGAL patch Online`  
  `KEY: TH2F	EMCTRQA_histMaxEdgePosEMCGAHOnline;1	Edge Position Max EMCGAH patch Online`  
  `KEY: TH2F	EMCTRQA_histMaxEdgePosEMCGAHOffline;1	Edge Position Max EMCGAH patch Offline`  
  `KEY: TH2F	EMCTRQA_histMaxEdgePosEMCJEHOnline;1	Edge Position Max EMCJEH pat`  

KEY is type of given object, next comes its name and then after semicolon, short description. 
To retrieve given object from TFile we use method (object_key*)Get("object_name");
For example: 
root [24] TH1F* hist = (TH1F*)file.Get("EMCTRQA_histFastORL0");
We can check whether our pointer is valid by trying to call method Draw() on it and see if histogram shown matches the one in TBrowser. After making sure pointer is valid we can then use this code to print on a terminal every value inside this histogram :  
	`for( int i = 1; i < hist->GetNbinsX(); ++i )`  
	`{`  
		`cout<<"i: "<<i<<", "<<hist->GetBinContent(i)<<endl;`  
	`}`  

