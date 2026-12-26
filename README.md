STN beta, levodopa OFF vs ON

Q? In Parkinson's disease, beta activity (13-30Hz) in the subthalamic nucleus (STN) is high, and levodopa is known to lower it. I wanted to see if I could find this in an open dataset myself.

Data
I used OpenNeuro ds004998 (Rassoulou et al., 2024)(https://openneuro.org/datasets/ds004998) (version 1.2.2). It has 20 people with Parkinson's disease, recorded one day after DBS surgery, OFF and ON levodopa. I used the STN-LFP channels(2000Hz) and only the part marked "rest", up to 300s. The raw data are not in this repo. 

Rassoulou, F., Steina, A., Hartmann, C. J., Vesper, J., Butz, M., Schnitzler, A., & Hirschmann, J. (2024). Exploring the electrophysiology of Parkinson's disease with magnetoencephalography and deep brain recordings. Scientific data, 11(1), 889. https://doi.org/10.1038/s41597-024-03768-1

What I did
-Took the rest period from the annotations in each file.
-Made bipolar channels from neighbouring contracts. Before this, all contacts looked almost the same(r= 0.92-1.00) because they share one reference.
-Left out contacts marked bad, and kept a pair only if it was good both OFF and ON. One hemisphere had no good pair, so I had 39 hemispheres.
-Computed the spectrum (Welch, 2s windows, 1-45Hz) and beta as a percentage of total power.
-In each hemisphere I took the pair with the highest beta OFF, then averagedd the two sides, so each person gives one number.
-Compared OFF and ON with a paired Wilcoxon test (n=20)

I wrote this plan in the notebook before running the group statistics. I also planned two other ways to pick the channel, to see if the result depends on that choice.


Result
Beta went down with levodopa in 15 of 20 people. The median went from 20.0% to 14.6%(Wilcoxon p=0.0027)

The other two ways of picking the channel gave the same 15/20 (p=0.0007 and p=0.0042). The p-value was smallest when the choice was based only on OFF. I think this is regression to the mean: a channel picked because it is high OFF is partly high by chance.

Low beta (13-20Hz) also went down (14/20, p=0.0095). High beta (20-30Hz) is only exploratory (13/20, p=0.019).

Checks
-I built the method while looking at patient1, so I ran the test without them too. The result was the same (15/19, p = 0.0020).
-One person had a big rise in low beta. I kept them in. Without them the result was the same direction.

Limitations
-The recording were one day after surgery. The stun effect may already lower beta.
-5 people did not show a decrease. The contact may be outside the motor part of the STN, but I cannot check that here.
-Most rest periods come just before an arm task, so waiting for the movement may affect beta.
-Beta is relative power, so changes in other bands can move it.
-Only 20 people.

Files, How to run
Python with MNE, pandas, scipy and matplotlib. Download the data(about 85GB).
`notebooks/01_one_patient.ipynb`: one person, step by step
`notebooks/02_all_patient.ipynb`: all 20 people, plan, statistics, checks
`results/`: beta tables
`figures/beta_off_on.png`

How I made this:
I used Claude (an AI assistant) as a tutor and coding helper: it explained the methods, wrote and tested parts of the code, and reviewed my work. The analysis plan and the key decisions (the main analysis, keeping the outlier, the checks) are mine. I ran every step myself and can explain each one.
