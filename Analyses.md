Correlated variables reduce the ECR of the model.
(Give same variable as input twice. - perfect correlation. Doesn't work. As expected)

So, correlation removed.

PCA: Principal Component returned by PCA do not necessarily give good output, which is usually the case with usual regression techniques.

Discretization: Usually smaller number of bins give a good ECR value. Mainly because as bins increase the data becomes more and more sparse.
Discretization done both based on Clustering (MeanShift) and also based on equal width bins (pandas.cut)

Finding optimal number of bins for a continuous variable based on ECR.
Most of the attributes end up with small number of bins

Discretization based on Clustering technique (MeanShift) doesn't yield good results (ECR Value)

Attributes which yield good results individually need not yield good results together (ECR Value)
So, to find optimal bins for more than one attribute together, previously discretized variables are also included in the model (to calculate ECR)

This helps identifying attributes which do not perform good together. Such combinations are avoided in further iterations.