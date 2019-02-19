# Producing Glauber files

## Default production:

runAndSaveNtuple(10000,"Pb","Pb",67.6,0.4,"glauber_PbPb_default_v1p5_10k.root")


## Systematic for radius:

line 367: fR = 6.62 -> fR = 6.56 
runAndSaveNtuple(10000,"Pb","Pb",67.6,0.4,"glauber_PbPb_R656_v1p5_10k.root")

line 367: fR = 6.56 -> fR = 6.68
runAndSaveNtuple(10000,"Pb","Pb",67.6,0.4,"glauber_PbPb_R668_v1p5_10k.root")


## Systematic for skin depth:

line 367: fR = 6.62 (default), and fA = 0.546 -> fA = 0.536
runAndSaveNtuple(10000,"Pb","Pb",67.6,0.4,"glauber_PbPb_Skin536_v1p5_10k.root")

line 367: fR = 6.62 (default), and fA = 0.556
runAndSaveNtuple(10000,"Pb","Pb",67.6,0.4,"glauber_PbPb_Skin556_v1p5_10k.root")


## Systematic for cross section:

line 367: all parameters change to default

runAndSaveNtuple(10000,"Pb","Pb",67.0,0.4,"glauber_PbPb_Cross670_v1p5_10k.root")

runAndSaveNtuple(10000,"Pb","Pb",68.2,0.4,"glauber_PbPb_Cross682_v1p5_10k.root")

# Obtain the systematic uncertainties

## Get the Mean value of Npart and Ncoll from each file produced above.

## Systematic uncertainty for each source in percent

 sys = |Npart_sys-Npart_default|/Npart_default

 For each source, you will get two sys uncertainties from the two files. You can choose the larger one as the systematic from this source

## Total systematic uncertainty in percent

total_sys = sqrt( sys_Radius * sys_Radius + sys_SkinDepth * sys_SkinDepth + sys_CrossSection * sys_CrossSection)


# Homework: 

Estimate the total systematic uncertainty for Npart and Ncoll (all the events in the files, no centrality selection)


