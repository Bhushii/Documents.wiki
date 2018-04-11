### Exercise 1 Consider two vectors, x, y 
		x=c(4,6,5,7,10,9,4,15) 
		y=c(0,10,1,8,2,3,4,1)
		What is the value of: x*y

	> x*y
	[1]  0 60  5 56 20 27 16 15


### Exercise 2 Consider two vectors, a, b
		a=c(1,2,4,5,6) 
		b=c(3,2,4,1,9) 
		What is the value of: cbind(a,b)

	> cbind(a,b)
		 a b
	[1,] 1 3
	[2,] 2 2
	[3,] 4 4
	[4,] 5 1
	[5,] 6 9


### Exercise 3 Consider two vectors, a, b
	a=c(1,5,4,3,6) 
	b=c(3,5,2,1,9) 
	What is the value of: a<=b
	> a<=b
	[1]  TRUE  TRUE FALSE FALSE  TRUE


### Exercise 4 	Consider two vectors, a, b
		a=c(10,2,4,15) 
		b=c(3,12,4,11) 
		What is the value of: rbind(a,b)

	> rbind(a,b)
	[,1] [,2] [,3] [,4]
	a   10    2    4   15
	b    3   12    4   11


### Exercise 5 	If x=c(1:12) 
	What is the value of: dim(x) 
	What is the value of: length(x)

	> dim(x)
	NULL
	> length(x)
	[1] 12

	
### Exercise 6 	If a=c(12:5) 
	What is the value of: is.numeric(a)

	> a=c(12:5)
	> a
	[1] 12 11 10  9  8  7  6  5
	> is.numeric(a)
	[1] TRUE


### Exercise 7 	Consider two vectors, x, y
	x=c(12:4) 
	y=c(0,1,2,0,1,2,0,1,2) 
	What is the value of: which(!is.finite(x/y))

	> x
	[1] 12 11 10  9  8  7  6  5  4
	> y
	[1] 0 1 2 0 1 2 0 1 2

	> which(!is.finite(x/y))
	[1] 1 4 7


### Exercise 8 	Consider two vectors, x, y
	x=letters[1:10] 
	y=letters[15:24] 
	What is the value of: x<y

	> x=letters[1:10]
	> y=letters[15:24]
	> x
	 [1] "a" "b" "c" "d" "e" "f" "g" "h" "i" "j"
	> y
	 [1] "o" "p" "q" "r" "s" "t" "u" "v" "w" "x"
	> x<y
	 [1] TRUE TRUE TRUE TRUE TRUE TRUE TRUE TRUE TRUE TRUE

### Exercise 9 If x=c('blue','red','green','yellow') 
	What is the value of: is.character(x)

	> x=c('blue','red','green','yellow')
	> x
	[1] "blue"   "red"    "green"  "yellow"
	> is.character(x)
	[1] TRUE
	
### Exercise 10 	If x=c('blue',10,'green',20) 
	What is the value of: is.character(x)
	
	> x=c('blue',10,'green',20)
	> x
	[1] "blue"  "10"    "green" "20"  
	> is.character(x)
	[1] TRUE


===================================== Exercise #2 =====================================

### Exercise 1 If x <- "Good Morning! ", find out the number of characters in X 
a. 1 b. 14 c. 13
	> x = "Good Morning! "
	> x
	[1] "Good Morning! "
	> nchar(x)
	[1] 14

### Exercise 2 Consider the character vector x = c("Nature’s", "Best "), how many characters are there in x? a. 12 b. 13 c. 8,5
	> x = c("Nature’s", "Best ")
	> nchar(x)
	[1] 8 5


### Exercise 3 If x <- c("Nature’s"," At its best ") , how many characters are there in x? a. 19 b. 8, 13 c. 8, 9
	> nchar(x)
	[1]  8 13

### Exercise 4 If fname <- "James" and lname <- "Bond", write some R code that will produce the output "James Bond".
	> paste(fname, lname)
	[1] "James Bond"


### Exercise 5 If m <- "Capital of America is Washington" then extract the string "Capital of America" from the character vector m.

	> substr(m,1,regexpr(' is Wash', m))
	[1] "Capital of America "


### Exercise 6 Write some R code to replace the first occurrence of the word "failed" with "failure" in the string "Success is not final, failed is not fatal".
x="Success is not final, failed is not fatal"
	> x="Success is not final, failed is not fatal"
	> sub("failed","failure",x)
	[1] "Success is not final, failure is not fatal"


### Exercise 7 Consider two character vectors: Names <- c("John", "Andrew", "Thomas") and Designation <- c("Manager", "Project Head", "Marketing Head"). Write some R code to obtain the following output. Names Designation 1 John Manager 2 Andrew Project Head 3 Thomas Marketing Head
	> Names = c("John", "Andrew", "Thomas")
	> Designation <- c("Manager", "Project Head", "Marketing Head")
	> cbind(Names,Designation)
		 Names    Designation     
	[1,] "John"   "Manager"       
	[2,] "Andrew" "Project Head"  
	[3,] "Thomas" "Marketing Head"


### Exercise 8 Write some R code that will initialise a character vector with fixed length of 10.
	> letters[1:10]
	 [1] "a" "b" "c" "d" "e" "f" "g" "h" "i" "j"
	> z=letters[1:10]
	> length(z)
	[1] 10


### Exercise 9 Write some R code that will generate a vector with the following elements, without using loops. "aa" "ba" "ca" "da" "ea" "ab" "bb" "cb" "db" "eb" "ac" "bc" "cc" "dc" "ec" "ad" "bd" "cd" "dd" "ed" "ae" "be" "ce" "de" "ee"



### Exercise 10 Let df <- data.frame(Date = c("12/12/2000 12:11:10")) . Write some R code that will convert the given date to character values and gives the following output: "2000-12-12 12:11:10 GMT"
> aaj=Sys.Date()
> aaj
[1] "2018-04-11"


