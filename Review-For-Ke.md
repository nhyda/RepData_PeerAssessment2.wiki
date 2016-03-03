## It is a great analysis given the time limitation. 
* I think it is very important that you processed the Remarks and correct corresponding data accordingly in your code.
* it is a very cool transformation of PROPDMGEXP column, I just throw the number and "h" away. I like yours more and it make sense. 
* I like the idea to stratify data by state. it is a very cool plot. Now I know how to label section on the marplot 

* A few suggestions I can think of. 
1. would it be better that the order of state for each EVTYPE is not alphabet but by their actual number. 
1. would it be better if XX state cutoff is dynamic instead of fixed. So we can see top 5 or 3 state for each EVtype instead of one XX state for FLOOD for example. 

* you do have a lot of hard-coded code for data filter, I think it would be better to generalized to handle new analysis with new data. Especially the plot for top 10 category. 