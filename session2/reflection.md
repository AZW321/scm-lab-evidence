1\. How do Issues and pull requests together support change control?



The Issue explains why a change is needed. The pull request holds the change so it can be reviewed before merging. Writing "Closes #1" linked them, so the change can be traced back to its reason.



2\. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?



Two branches changed the same line in conflict-demo.md to different values. Git could not choose, so I had to decide. Teams can reduce this by pulling often and keeping branches small.



3\. What would be lost if people merged straight into main without a pull request?



Changes would not be reviewed, so mistakes could break main. There would be no record of discussion or approval. The link between the change and its Issue would also be lost.

