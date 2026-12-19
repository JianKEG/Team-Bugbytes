Lab02 Report
-

|     |  model	 | setting           | validation macro F1 |
| :-- | :------ | :---------------- | :------------------ |
| 0   | logreg  | C = 0.1	          | 0.709               |
| 1   | logreg  | C = 1	            | 0.713               |
| 2   | logreg  | C = 10	           | 0.711               |
| 3   | forest  | max_depth = None	 | 0.714               |
| 4   | forest  | max_depth = 20    | 0.726               |
| 5   | forest  | max_depth = 30	   | 0.714               |

### Which model would you trust for an early-warning system?
- The max_depth=20, on the test set it reaches 0.751 and 0.704 macro F1.
### Which class does it struggle with? (Use per-class recall and the confusion matrix.
- It most stuggle with Enrollment, has a recall of 0.560 and 40 were predicted to Graduate and 30 for dropout
### One deployment risk.
- About 30% of actual dropouts in the test set weren't flagged as Dropout, and 13% (37 of 284) were predicted to graduate.
