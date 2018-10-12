https://www.machinelearningplus.com/python/101-numpy-exercises-python/
How to create a boolean array
np.ones((3,3), dtype=bool)

复制数组
np.r_[np.repeat(a, 3), np.tile(a, 3)]

■ How to get the common items between two python numpy arrays:
取相同数据·  
np.intersect1d(a,b)

■去除在B中的数据：
np.setdiff1d(a,b)  

去除a中重复数据：
np.unique(a)  

How to make a python function that handles scalars to work on numpy arrays:
np.vectorize(funobj)  

How to swap two columns in a 2d numpy array:
arr[:,[2,1,0]]  

How to extract all numbers between a given range from a numpy array?:  
<pre>
a = np.arange(15)

# Method 1
index = np.where((a >= 5) & (a <= 10))
a[index]

# Method 2:
index = np.where(np.logical_and(a>=5, a<=10))
a[index]
#> (array([6, 9, 10]),)

# Method 3: (thanks loganzk!)
a[(a >= 5) & (a <= 10)]
</pre>

How to print only 3 decimal places in python numpy array?
np.set_printoptions(precision=3)


How to pretty print a numpy array by suppressing the scientific notation (like 1e10)?
np.set_printoptions(suppress=True)

如何向 Python NumPy 导入包含数字和文本的数据集，同时保持文本不变？
dtype='object'

np.random.random　と　np.random.randの違いは何？
