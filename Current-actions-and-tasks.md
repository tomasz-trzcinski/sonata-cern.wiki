# Current situation #

Daniele said, we can start working on simple DQM Shifter training, but both ideas still will be discussed by him and Barth after latter will come back from his holidays. Second idea still waits for approval and confirmation about possibility of using test environment.

# Better DQM Shifter training #
Our current and first task is to prepare a better training environment for future shifters. To do this we should prepare some webpage that is similar to amoreGui look. On its bookmarks we will show the current trainee some histograms and some additional information like run type and duration and based on that he'll have to decide whether an action is needed or not. It will allow us to have better understanding of what are rules that should be obeyed during the run. 

At first we will create a simple web interface that shows just png's of histograms, that we can simply extract from the logbook. Then after the succesful presentation we will discuss with Barth and Daniele new improvements.

# Automatic DQM Shifter check #

Second program that was proposed was an automatic checker for given rules. It will allow to ease work of a shifter and eventually replace him. Summary of a program :         
After thinking for some time I came up with an idea to instead of creating complicated neural networks, we could create a program that would be able to monitor all those histograms based on customizable rules. Most of the checks that shifter has to do are actually pretty simple and could be written down as simple 'if' statements like: if box is red and run is PHYSICS and run duration > 20min call an expert. I think that if we would supply detectors experts with a program that allows them to create and manage those rules and a second one that would obey those rules and made checks based on them we would be able if not fully replace the shifter then at least make it so small that it might be merged with another one (like DQM merged with Offline). It would also make this program independent from us, because all the needed changes to its behaviour would have been done via the experts. Also all those changes from blackboards and from temporary issues would require just updating few rules and restarting a program instead of retraining a network.       
            
Main problem with that approach is how to test it and later deploy. However my talk with Daniele revealed that in fact there is a testing environment that we could use. But this idea still needs more approval to start its deployment.