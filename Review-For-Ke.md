## It is a great analysis given the time limitation. 
1.  I think it is very important that you processed the Remarks and correct corresponding data accordingly in your code.
1.  it is a very cool transformation of PROPDMGEXP column, I just throw the number and "h" away. I like yours more and it make sense. 
1.  I like the idea to stratify data by state. it is a very cool plot. Now I know how to label section on the marplot 

* A few suggestions I can think of

1. would it be better that the order of state for each EVTYPE is not alphabet but by their actual number. 
1. would it be better if XX state cutoff is dynamic to exclude the top 3 for each EVTYPE instead of fixed for all EVtype. So we can see top 3 state for each EVtype (I am thinking of the benefit for an interactive application that user can zoom in on each EVtype so they don't see only one XX state for FLOOD for example). 

1.  you do have a lot of hard-coded code for data filter. I is highly reproducible for this data. But I think it would be better to generalized the method to handle new analysis with new data. Especially the plot for top 10 category. 