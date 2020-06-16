Welcome to the BDP-ICP3 wiki!

This icp is about implementing matrix Multiplication using map reduce algorithm.

Here is the main class which is responsible for the flow and execution of mapper and reducer classes.

![](https://github.com/sowmyareddy14/BDP-ICP3/blob/master/Documentation/matricMultiply.png)

mapper class main function is to generate key value pair , this mapper class generates key-value for both the input matrices.

![](https://github.com/sowmyareddy14/BDP-ICP3/blob/master/Documentation/mapperclass.png)

Reducer class sorts each key value pairs and then multiplication of matrices is done.

![](https://github.com/sowmyareddy14/BDP-ICP3/blob/master/Documentation/reduce.png)

matrix-1 Input is given as below

![](https://github.com/sowmyareddy14/BDP-ICP3/blob/master/Documentation/%20matrix1.png)

matrix-2 Input is given as below

![](https://github.com/sowmyareddy14/BDP-ICP3/blob/master/Documentation/matrix2.png)

Output is generated as below

![](https://github.com/sowmyareddy14/BDP-ICP3/blob/master/Documentation/outputmatrix.png)

