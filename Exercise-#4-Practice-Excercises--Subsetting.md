### Exercise 1 Use logical operators to output only those rows of data where column  mpg  is between 15 and 20 (excluding 15 and 20).

	MyCars[MyCars$mpg>15 & MyCars$mpg<20,]


### Exercise 2 Use logical operators to output only those rows of data where column cyl is equal to 6 and column am is not 0.

	MyCars[MyCars$cyl==6 & MyCars$am!=0,]


### Exercise 3 Use logical operators to output only those rows of data where column gear or carb has the value 4.
	MyCars[MyCars$gear==4 | MyCars$carb==4,]


### Exercise 4 Use logical operators to output only the even rows of data.
	MyCars[seq(0,nrow(MyCars),2),]
	MyCars[c(F,T),]

### Exercise 5 Use logical operators and change every fourth element in column  mpg  to 0.
	MyCars$mpg[c(F,F,F,T)]=0


### Exercise 6 Output only those rows of data where columns vs and am have the same value 1, solve this without using  ==  operator.
	MyCars[MyCars$vs & MyCars$am,]
	or
	MyCars[MyCars$vs==1 & MyCars$am==1,]

### Exercise 7
(TRUE + TRUE) * FALSE , what does this expression evaluate to and why?

	TRUE=1
	FALSE=0
	(1+1)*0 =0

# Exercise 8 Output only those rows of  data where at least vs or am have the value 1, solve this without using  ==  or  !=.
# 	MyCars[MyCars$vs | MyCars$am,]


# Exercise 9 Explain the difference between  | ,  || ,  &  and  &&.

# 	&& evaluates only one of the condition and only if it's TRUE will it evaluate the second condition. 
# 	& on the other hand evaluates both expressions and compares them. 

# 	| and || have the same difference as the above

# 	so if there is a condition as 3<4 || 7/"b" it wont flag an error as 3<4 is TRUE so 7/"b" is never evaluated. 

# 	However 3<4 | 7/"b" will flag an error as you cannot divide by a character. 

# 	&& is generally used in control flow (ifelse) and & is used in vectorization


### Exercise 10 Change all values that are 0 in the column  am  in  data  to 2.
	MyCars$am[MyCars$am==0]=2


### Exercise 11 Add 2 to every element in the column vs without using numbers.
	MyCars$vs=MyCars$vs-2*(TRUE)


### Exercise 12 Output only those rows of data where vs and am have different values, solve this without using ==  or  !=.
	MyCars[xor(MyCars$vs,MyCars$am),]

