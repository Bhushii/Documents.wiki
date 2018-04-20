# [apply]

Parallel processing is done using apply

	> x=c(1:10)
	> sqrt(x)

## FOR ONE DINENSIONAL VECTOR
	sapply(x,sqrt) => parallel processing. This will call sqrt function seperately for all the vector element
	lapply()

	> lapply(x,sqrt)
	[[1]]
	[1] 1

	[[2]]
	[1] 1.414214

	[[3]]
	[1] 1.732051

	[[4]]
	[1] 2

	[[5]]
	[1] 2.236068

	[[6]]
	[1] 2.44949

	[[7]]
	[1] 2.645751

	[[8]]
	[1] 2.828427

	[[9]]
	[1] 3

	[[10]]
	[1] 3.162278

	> sapply(x,sqrt)
	 [1] 1.000000 1.414214 1.732051 2.000000 2.236068 2.449490 2.645751 2.828427
	 [9] 3.000000 3.162278



APPLY => for parallel processing for 2 dimensional 

## For multi dimensional 

	> y=matrix(1:12, nrow=4)
	> y
		 [,1] [,2] [,3]
	[1,]    1    5    9
	[2,]    2    6   10
	[3,]    3    7   11
	[4,]    4    8   12

	
	> apply(y,1,sum) => sum as per row; here "1" represent row
	[1] 15 18 21 24

	> apply(y,2,sum) => summing as per column; here "2" represent row
	[1] 10 26 42

	# this is equivalent to apply(y,1,sum)
	> rowSums(y)
	[1] 15 18 21 24

	# this is same as apply(y,2,sum)
	> colSums(y)
	[1] 10 26 42

=======================================

# USER DEFINED FUNCTIONS

Naming convention

FunctionTest => when creating the function
DataMtCars => when storing the data 

	FunctionTest=function(){
	print("")

	FunctionTest1=function(){
	print("Hello R!")
	}

# to see the source code of the function
	> FunctionTest1
	function(){
	print("Hello R!")
	}

	> FunctionTest1()
	[1] "Hello R!"

-=-=-=-=-=-=-=-=-=-=-

# Function with Parameters

	> FunctionTest2=function(inputstr1){
	+ print(paste("your input is", inputstr1))
	+ }

	> FunctionTest2()
	Error in paste("your input is", inputstr1) : 
	  argument "inputstr1" is missing, with no default
	> 

	> FunctionTest2("Bhushan")
	[1] "your input is Bhushan"

	> FunctionTest2=function(inputstr1="Chandra"){
	+ print(paste("your input is", inputstr1))
	+ }

	> FunctionTest2()
	[1] "your input is Chandra"

	> FunctionTest2("Bhushan")
	[1] "your input is Bhushan"

	> FunctionTest2(10)
	[1] "your input is 10"
	>

	> FunctionTest2(TRUE)
	[1] "your input is TRUE"

	> FunctionTest2(mtcars)
	 [1] "your input is c(21, 21, 22.8, 21.4, 18.7, 18.1, 14.3, 24.4, 22.8, 19.2, 17.8, 16.4, 17.3, 15.2, 10.4, 10.4, 14.7, 32.4, 30.4, 33.9, 21.5, 15.5, 15.2, 13.3, 19.2, 27.3, 26, 30.4, 15.8, 19.7, 15, 21.4)"                    
	 [2] "your input is c(6, 6, 4, 6, 8, 6, 8, 4, 4, 6, 6, 8, 8, 8, 8, 8, 8, 4, 4, 4, 4, 8, 8, 8, 8, 4, 4, 4, 8, 6, 8, 4)"                                                                                                            
	 [3] "your input is c(160, 160, 108, 258, 360, 225, 360, 146.7, 140.8, 167.6, 167.6, 275.8, 275.8, 275.8, 472, 460, 440, 78.7, 75.7, 71.1, 120.1, 318, 304, 350, 400, 79, 120.3, 95.1, 351, 145, 301, 121)"                       
	 [4] "your input is c(110, 110, 93, 110, 175, 105, 245, 62, 95, 123, 123, 180, 180, 180, 205, 215, 230, 66, 52, 65, 97, 150, 150, 245, 175, 66, 91, 113, 264, 175, 335, 109)"                                                     
	 [5] "your input is c(3.9, 3.9, 3.85, 3.08, 3.15, 2.76, 3.21, 3.69, 3.92, 3.92, 3.92, 3.07, 3.07, 3.07, 2.93, 3, 3.23, 4.08, 4.93, 4.22, 3.7, 2.76, 3.15, 3.73, 3.08, 4.08, 4.43, 3.77, 4.22, 3.62, 3.54, 4.11)"                  
	 [6] "your input is c(2.62, 2.875, 2.32, 3.215, 3.44, 3.46, 3.57, 3.19, 3.15, 3.44, 3.44, 4.07, 3.73, 3.78, 5.25, 5.424, 5.345, 2.2, 1.615, 1.835, 2.465, 3.52, 3.435, 3.84, 3.845, 1.935, 2.14, 1.513, 3.17, 2.77, 3.57, 2.78)"  
	 [7] "your input is c(16.46, 17.02, 18.61, 19.44, 17.02, 20.22, 15.84, 20, 22.9, 18.3, 18.9, 17.4, 17.6, 18, 17.98, 17.82, 17.42, 19.47, 18.52, 19.9, 20.01, 16.87, 17.3, 15.41, 17.05, 18.9, 16.7, 16.9, 14.5, 15.5, 14.6, 18.6)"
	 [8] "your input is c(0, 0, 1, 1, 0, 1, 0, 1, 1, 1, 1, 0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 0, 0, 0, 0, 1, 0, 1, 0, 0, 0, 1)"                                                                                                            
	 [9] "your input is c(1, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 1, 1, 0, 0, 0, 0, 0, 1, 1, 1, 1, 1, 1, 1)"                                                                                                            
	[10] "your input is c(4, 4, 4, 3, 3, 3, 3, 4, 4, 4, 4, 3, 3, 3, 3, 3, 3, 4, 4, 4, 3, 3, 3, 3, 3, 4, 5, 5, 5, 5, 5, 4)"                                                                                                            
	[11] "your input is c(4, 4, 1, 1, 2, 1, 4, 2, 2, 4, 4, 3, 3, 3, 4, 4, 4, 1, 2, 1, 1, 2, 2, 4, 2, 1, 2, 2, 4, 6, 8, 2)"                                                                                                            
	> 


	
	FunctionSum=function(inputno1=10, inputno2=20){
	print (paste("Sum of the number", inputno1, "and", inputno2, "is ", inputno1+inputno2))
	}

xxx
	FunctionSum2=function(inputno1=10, inputno2=20){
	if xor(is.numeric(inputno1) & is.numeric(inputno2)){
	return(inputno1+inputno2)}
	}


## Exmaple from PDF

	commissionCalc=function(amount){ 
	c1=0.2 
	c2=0.4
	if(amount>1000){return (amount*c1)} else {
	if(amount<=1000) {return (amount*c2)}}}

	> commissionCalc(2000)
	[1] 400
	> commissionCalc(1000)
	[1] 400
	> 


	> amounts=c(200,300,500 ,2000,4000) 
	> commissionCalc(amounts)
	[1]   80  120  200  800 1600
	Warning messages:
	1: In if (amount > 1000) { :
	  the condition has length > 1 and only the first element will be used
	2: In if (amount <= 1000) { :
	  the condition has length > 1 and only the first element will be used
	> 

## If condition cannot handle more than one hence the first element is used and all the parameters are multiplied by c2 which is true for the first parameters

USE sapply 
	> sapply(amounts,commissionCalc)
	[1]  80 120 200 400 800
	


	FunctionTest4=function(){
	xyz=xyz+10
	print(ls())
	print(paste("the value of xyz is:",xyz))
	}


# Sequence of searching the objects 
	1. inside function
	2. inside argument
	3. Local user workspace
	4. Global workplace

All the local variable is finished once the execution is finished in this case xyz



Bad example of creating function and variable
x=10

	testing=function() { 
	x=x+5 
	squareX = function(x) { 
	return(x*x) } 
	return(squareX(x)) 
	}


	FunctionShowDims = function(datairis){
	if (class(datairis)=="data.frame"){
	print(paste("No of rows in iris is", nrow(datairis)))
	print(paste("No of columns in iris is",ncol(datairis)))
	}
	else{
	print("Obj is not data frame")
	}
	}


	> FunctionShowDims = function(datairis){
	+ print(paste("No of rows in iris is", nrow(datairis)))
	+ print(paste("No of columns in iris is",ncol(datairis)))
	+ }
	> FunctionShowDims(iris)
	[1] "No of rows in iris is 150"
	[1] "No of columns in iris is 5"
	> 

=============================================

1. Write a function which takes 2 inputs (data + number) and prints that many top rows from given data frame funcPrintTopRows(iris,20)

`	myfunctop20=function(mydatairis,myrows=20){`
	`head(mydatairis,myrows) `
	`}`

2. Write a function which takes 1 input as dataframe and prints all columns names and data types FuncPrintColInfo(iris)

`	funcprintcolinfoiris=function(mydatairis,typ){ `
	`sapply(mydatairis,typ) `
	`}`

`	funcprintcolinfoiris(iris,"class")`

3. Write a function to print only even rows of a data frame FunPrintEvenRows(iris)

`	funcprintevenrows= function(myiris){ `
	`myiris[seq(0,nrow(myiris),2),] `
	`}`


`	funcprintevenrows= function(myiris,eorodd=1){ `
	`if (eorodd==0 | eorodd==1){ `
	`myiris[seq(eorodd,nrow(myiris),2),] } else {`
	`print("Enter 0 or 1 only")} }`

4. Write a function to print only odd rows of a data frame FunPrintOddRows(iris)

`	funcprintevenrows= function(myiris){ `
	`myiris[seq(1,nrow(myiris),2),] }`

`	funcprintevenrows= function(myiris,eorodd=1){ `
	`if (eorodd==0 | eorodd==1){ myiris[seq(eorodd,nrow(myiris),2),] } else {`
	`print("Enter 0 or 1 only")} }`

5. Write a function to print last 3 columns of data frame passed FunLast3Cols(iris)

`	funclast3cols=function(myiris){ `
	`iris[,(ncol(iris)-2):ncol(iris)] `
	`}`

6. Write a function taking 3 arguments and subset the data frame using if FunSubSet(iris,"species","setosa") species == setosa FunSubSet(iris,"gear","setosa") => gear ==3

`	funcsubset=function(myiris,colname,filtervalue){ `
	`myiris[(myiris$colname)==filtervalue,] `
	`}`

`	funcsubset=function(myiris,filtervalue){ `
	`myiris[myiris$Species==filtervalue,] `
	`}`

