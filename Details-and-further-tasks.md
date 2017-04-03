
**Feature discretization**: From the set of all attributes, continuous attributes are identified. For this, each variable with real (float values) are selected as continuous and discrete variables, the Feature_table.xlsx was used to identify the categorical and continuous variables based on the semantics of the attributes and also based on the number of distinct values in the data for each variable.

For discretization, the pandas.cut function was used to create equal width bins for each continuous attribute

Overall, approximate 100 continuous variables were identified.

**Correlation**: Before applying any feature reduction techniques, the data was checked for any highly correlated variables. This helps identify only useful features. 
Correlation matrix was calculated for the 100 continuous variables. Out of these pairs of variables with correlation greater than 0.8 were identified. These were approx 35.

**Feature reduction/Feature selection**: For feature selection, PCA has been used to extract the minimum number of features with approx 95-99% variance.

**Forward subset selection**:
Initially, forward subset selection was applied to the set of discrete valued attributes to identify 2 attributes such that they lead to maximum ECR.
Through this method, we got maximum ECR value of ~75.0

Next Step: Use the reduced features (continuous) along with the categorical variables, to run either a Best subset selection or a forward subset selection technique to find a set of attributes which give best ECR value.
