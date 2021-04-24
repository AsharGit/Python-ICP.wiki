# a. Description about the ICP 
In this ICP we have 3 tasks
1. Run sentiment analysis on a sample sentence
2. Use GridSearch to find the best accuracy from epoch and batch size options
2. Differentiate between real and spam messages

# b. Objective 
Our objective for this ICP is to create a neural network that is capable of accurately analyzing words for sentiment related to texts.

# c. Design/ implementation(include screenshots with explanations)
## Save the model from the source provided
![](https://github.com/AsharGit/Python-ICP/blob/main/Screenshots/ICP-12/codesave.png)
## Load model and analyze sample text
![](https://github.com/AsharGit/Python-ICP/blob/main/Screenshots/ICP-12/codesentence.png)
## Output
![](https://github.com/AsharGit/Python-ICP/blob/main/Screenshots/ICP-12/outputsentence.png)
## Options of Batch size and Epochs to test the best results from the combination
![](https://github.com/AsharGit/Python-ICP/blob/main/Screenshots/ICP-12/codegrid.png)
## Output
![](https://github.com/AsharGit/Python-ICP/blob/main/Screenshots/ICP-12/outputgrid.png)
## Only a few changes required from original source, such as the result being binary now instead of 3
![](https://github.com/AsharGit/Python-ICP/blob/main/Screenshots/ICP-12/codemodel.png)
## Output
![](https://github.com/AsharGit/Python-ICP/blob/main/Screenshots/ICP-12/outputspam.png)
# d. Video link
https://youtu.be/OioznRMrdQs

# e. Conclusion 
## i. The accuracy on the analysis of sentences was more difficult due to words being more complex and context reliant.

## ii. What the challenge you have faced
### Like previous times, the analysis can be resource hungry and can take quite a lot of time at execution.