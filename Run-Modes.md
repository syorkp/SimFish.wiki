A run configuration is set by a list of dictionaries, each dictionary corresponding to a trial. 

Handing of these options is done in the TrialManager class. 

See example run configurations in configuration_examples[configuration_examples.py](https://github.com/syorkp/SimFish/blob/proj_vision_az/Configurations/Run-Configurations/configuration_examples.py).py file. 


There are four options for Run Mode: 

1. **Training** – To Train agents 
2. **Assay** – Normal assay mode 
3. **Split-Assay** – On incidence of a specified event in normal assay mode, run the remainder of the episode with and without a specified modification. 
4. **Assay-Analysis-Across-Scaffold** – Run specified assays, then apply an analysis script to the data generated, for saved checkpoints at each scaffold point. 

 

# Training Mode 

Basic options (to specify Training mode): 

> * "Model Name": "example_name",
> * "Environment Name": "example_parameters",
> * "Trial Number": 1,
> * "Run Mode": "Training",
> * "Learning Algorithm": "DQN", (or PPO)

Optional parameters: 

> * "Using GPU": False, (default True) 

 

# Assay Mode (specific) 

All assay modes handled by [AssayService](https://github.com/syorkp/SimFish/blob/master/Services/assay_service.py), as well as PPOAssayService and DQNAssayService. 
 

## Assay 

> * **"Model Name": "example_name"**, 
> * **"Environment Name": "example_parameters"**, 
> * **"Trial Number": 1**,  
> * **"Learning Algorithm": "DQN"**, 
> * **"Run Mode": "Assay"**, 
> * **"Assay Configuration Name": "Behavioural-Data-Free"**,  _(The name of the .h5 file to which data is saved)_
> * **"behavioural recordings": ["environmental positions"]**,  _(will record everything in the environment, as well as naturally recording fish actions, observations etc. Naturally. Legacy from when disk space was more of a concern – had more options)_ 
> * **"network recordings": ["rnn_shared", "internal_state"]**,  _(the names of the network layers to record) NOTE: Not set up to record layers besides these two since change from dynamic base network._
> * **"Assays"**: [ 
> * { 
> * **"assay id": "Naturalistic"**,  _(name of .h5 group for each trial – concatenated with repeat index)_ 
> * **"repeats": 40**,  _(Number of trials to run)_ 
> * **"stimulus paradigm": "Naturalistic"**,  _(Free swimming/naturalistic trial, as in training, or Projection – see below)_ 
> * **"duration": 10000**,  _(max duration of each trial in steps)_
> * **"tethered": False**,  _(whether fish actions have effect, see below)_ 
> * **"save frames": False**,  _(autogenerate video at end of each episode) _
> * **"use_mu": True**,  _(PPO only, use the mean values outputted by networks, rather than sampling from distributions)_
> * }, 
> * ] 

Optional parameters: 

> * "Checkpoint": 67,  _(specify a particular checkpoint number to load from)_ 
> * "set random seed": False,  _(if True, remove randomness from trial)_ 

 

## Split-Assay 

Parameters in addition to base assay mode: 

> * "Run Mode": "Split-Assay", 
> * "Split Event": "One-Prey-Close", 
> * "Modification": "Nearby-Prey-Removal", 

 

## Assay-Analysis-Across-Scaffold 

Parameters in addition to base assay mode:  

> * "Run Mode": "Assay-Analysis-Across-Scaffold",  
> * "Config Modification": "Empty",  _(False/None will lead to just using the configuration at that scaffold point. Empty will remove all environmental features from the config – here is useful for turn analysis)_
> * "Delete Data": True,  _(autodelete data after analysis scripts have been run)_ 
> * "Analysis": [ 
> * { 
> * "analysis id": "Turn-Analysis", 
> * "analysis script": "Analysis.Behavioural.Exploration.turning_analysis_discrete",  _(location of analysis file)_
> * "analysis function": "plot_all_turn_analysis",  _(name of method to run)_ 
> * "analysis arguments": ["model_name", "assay_config_name", "Naturalistic", 10],  _(Arguments for analysis function. If these match any of the locals(), they will be set to the value of the locals – e.g. here, model_name is a variable already)_  
> * } 
> * ] 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

# Assay Mode (all) 

All the following options are available in each assay mode. 

 

## Tethered Mode 

In any mode, set "tethered": True to stop the actions of the fish having any effect on its positioning. 

Complements controlled stimulus mode below. 

 

## Controlled Stimulus Mode 

In any mode, set “stimulus paradigm”: “Projection”, to allow control of environmental features directly.  

Additional parameters for each Assay dictionary: 

        "stimulus paradigm": "Projection", 
        "random positions": False,  (in controlled stimulus mode, is the option to have randomly appearing stimuil) 
        "reset": False,  (option to restart the network trajectory after each presentation) 
        "moving": False,  (whether specified stimuli move. Can be False, Left, Right, Towards, Away) 
       "reset interval": 100, 
       "duration": 950, 

 

## Interventions 

There are 8 types of programmed interventions: 

Visual – Set the observation to spatially and temporally uniform mean values for each channel. Note will need to recalibrate the mean values for this. 

Energy state – Set the energy state to a specified trace. 

Efference copy – Set efference copy to specified trace. 

In light – For the in_light energy state (1 when in well lit region, 0 otherwise). 

Salt – Set salt concentration input to specified state. 

Fish position – Can relocate the fish at specific time points. 

Ablations – Set a particular layers weights to a provided matrix e.g. with specific units zeroed. 

RNN input – Set initial RNN state to a specific set of values. 

 

The first 6 are set separately each step, through provided timeseries.  

 

## Data Structure 

.h5 files are organised by groups. Each group corresponds to an episode of data.  

Each group contains multiple datasets, each an array of values recorded of a particular feature of the simulation/network. E.g. the “observation” dataset contains the observation received by the agent at each step of an episode. 

Use Analysis.load_data.py load_data function to get all the datasets for a group returned as a dictionary.  

 

Jagged array solution detail for prey positions etc.  

 