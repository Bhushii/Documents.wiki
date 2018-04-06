
> 1:4 + 5:8
[1]  6  8 10 12

>c(1, 2, 3, 4, 5) + c(5, 6, 7, 8, 9)
[1]  1  3 11 15 19


# DATA TYPES
## 1. Numeric
Decimal values are referred as numeric data types in R. This is the default working out data type. 
If you assign a decimal value for any variable x like given below, x will become a numeric type. 
	> a=6
	> class(a)
	[1] "numeric"
	> a=6.23
	> class(a)
	[1] "numeric"

## 2. Integer
If you want to create any integer variable in R, you have to invoke the as.integer() function to define any integer type data. You can be certain that y is definitely an integer by applying the is.integer() function. 
	> a=6.23
	> a
	[1] 6.23
	> class(a)
	[1] "numeric"
	> a=as.integer(a)
	> class(a)
	[1] "integer"
	> is.integer(a)
	[1] TRUE
	> a
	[1] 6

## 3. Complex
A complex value for coding in R can be defined using the pure imaginary values 'i'. 

## 4. Logical
A logical value is mostly created when comparison between variables are done
	> 4>6
	[1] FALSE

## 5. Character
A character object can be used for representing string values in R. 
You have to convert objects into character values using the as.character() function within your code like this:
	> a=as.character(6.23)
	> a
	[1] "6.23"
	> class(a)
	[1] "character"
	> is.character(a)
	[1] TRUE


# DATA STRUCTURES
## 1. Vector
Collection of values single dimension
Same Data Type
A vector can be used to represent a single variable in a data set. 
	> ownerId=c(1,2,3,4,5)
	> ownerId
	[1] 1 2 3 4 5
	> class(ownerId)
	[1] "numeric"
	> str(ownerId)
	 num [1:5] 1 2 3 4 5

	> x=c(1,2,3)
	> xx=c(4,5,6)
	> print (x+xx)
	[1] 5 7 9

	> vehicleOwner=c("Ravi","Suresh","Karthik","Omkar","Dinesh") 
	> vehicleOwner
	[1] "Ravi"    "Suresh"  "Karthik" "Omkar"   "Dinesh" 
	> str(vehicleOwner)
	 chr [1:5] "Ravi" "Suresh" "Karthik" "Omkar" "Dinesh"
	> class(vehicleOwner)
	[1] "character"

	 
	> vehicleCount=c(2,1,3,2,1)
	> vehicleCount
	[1] 2 1 3 2 1
	> class(vehicleCount)
	[1] "numeric"
	> str(vehicleCount)
	 num [1:5] 2 1 3 2 1

	
	y=c("one","two","three")
	yy=c("four" "five" "six" )
	> y
	[1] "one"   "two"   "three"
	> yy
	[1] "four" "five" "six" 
	> str(y)
	chr [1:3] "one" "two" "three"
	> yyy=c(y,yy)
	> yyy
	[1] "one"   "two"   "three" "four"  "five"  "six"  


## 2. Factor
Collection of values
Same Data Type
Fixed set of possible values
Similar to Vector except the values in factor are limited to fixed set of possible values. e.g. gender, marital status etc.

	> vehicleType=c("car","car","bike","car","bike")
	> class(vehicleType)
	[1] "character"
	> str(vehicleType)
	 chr [1:5] "car" "car" "bike" "car" "bike"
	> vehicleType=factor(vehicleType)
	> class(vehicleType)
	[1] "factor"
	> str(vehicleType)
	 Factor w/ 2 levels "bike","car": 2 2 1 2 1


## 3. Matrices
2 dimension collection of values
Same data type
The values are arranged in rows and columns

	> myMatrix=matrix(1:9, ncol=3)
	> myMatrix
		 [,1] [,2] [,3]
	[1,]    1    4    7
	[2,]    2    5    8
	[3,]    3    6    9
	> myMatrix=matrix(1:9, ncol=3, byrow=TRUE)
	> myMatrix
		 [,1] [,2] [,3]
	[1,]    1    2    3
	[2,]    4    5    6
	[3,]    7    8    9


## 4. ARRAY
The array data structure extends the idea of a matrix to more than two dimensions. 
For example, a three-dimensional array corresponds to a data cube. 
The array() function can be used to create an array
In the following code, a two-by-two-by-two, three-dimensional array is created

	> myArray=array(1:8, dim=c(2,2,2))
	> myArray
	, , 1

		 [,1] [,2]
	[1,]    1    3
	[2,]    2    4

	, , 2

		 [,1] [,2]
	[1,]    5    7
	[2,]    6    8


## 5. Data Frames
A collection of vectors that all have the same length
Different data type
A data frame can be used to represent an entire data set. 

	> vehicleDetails=data.frame(ownerId, vehicleOwner, vehicleType, vehicleCount)
	> vehicleDetails
	  ownerId vehicleOwner vehicleType vehicleCount
	1     101         Ravi         car            2
	2     102       Suresh         car            1
	3     103      Karthik        bike            3
	4     104        Omkar         car            2
	5     105       Dinesh        bike            1

	# dimnames, which will return the properties of rows and columns for the given data set
	> dimnames(vehicleDetails)
	[[1]]
	[1] "1" "2" "3" "4" "5"

	[[2]]
	[1] "ownerId"      "vehicleOwner" "vehicleType"  "vehicleCount"



## 6. Lists
Similar to data frames
column allowed to have a different length





=============================================================

length(object)	# number of elements or components
str(object)	# structure of an object
class(object)	# class or type of an object
names(object)	# names
c(object,object,...)	# combine objects into a vector
object	# prints the object
ls()	# list current objects
rm(object)	# delete an object
fix(object)	# opens editor to edit the object 
newobject <- edit(object)	# opens editor to edit copy and save as newobject
factor()	# to convert vector to factor
dimnames	#which will return the properties of rows and columns for the given data set
data()	#To see the list of pre-loaded data

cbind(object, object, ...)	# combine objects as columns
rbind(object, object, ...)	# combine objects as rows

=============================================================


NA This symbol represents a missing or unknown value.  

Inf  This symbol is used to represent infinity (as the result of an arithmetic expression). 
	> 1/0
	[1] Inf

NaN  This symbol is used to represent an arithmetic result that is undefined (Not A Number). 
> 0/0
[1] NaN

NULL Some R functions do not produce a result, so they return NULL.

Nomenclature - 
Making variable readable by mixture of lowercase and up-percase letters when typing the name; 
treat the symbol name like a sentence and start each new word with a capital letter (e.g., dateOfBirth). 
This naming mechanism is called “camelCase” (the uppercase letters form humps like the back of a camel). 



=============================================================

# EXERCISE

## Selecting a portion of the data based on the where/filter
## Sample Data

	> VehicleDetails
	  OwnerId VehicleOwner VehicleType VehicleCount
	1     101         Ravi         car            2
	2     102       Suresh         car            1
	3     103      Karthik        bike            3
	4     104        Omkar         car            2
	5     105       Dinesh        bike            1
	> 



## > #“Who owns the maximum count of vehicles in VehicleDetails dataframe?
	> vehicleDetails
	  ownerId vehicleOwner vehicleType vehicleCount
	1     101         Ravi         car            2
	2     102       Suresh         car            1
	3     103      Karthik        bike            3
	4     104        Omkar         car            2
	5     105       Dinesh        bike            1
	> vehicleDetails[vehicleDetails$vehicleCount==max(vehicleDetails$vehicleCount),]
	  ownerId vehicleOwner vehicleType vehicleCount
	3     103      Karthik        bike            3
	> 

## > #What is the max count of the vehicle type

	> vehicleDetails[vehicleDetails$vehicleCount==max(vehicleDetails$vehicleCount),3:4]
	  vehicleType vehicleCount
	3        bike            3
	> 



## # Print the first 2 records
	> VehicleDetails[1:2,]
	  OwnerId VehicleOwner VehicleType VehicleCount
	1     101         Ravi         car            2
	2     102       Suresh         car            1
	> 


# Print the last 3 records
	> VehicleDetails[(cnt-2):cnt,]
	  OwnerId VehicleOwner VehicleType VehicleCount
	3     103      Karthik        bike            3
	4     104        Omkar         car            2
	5     105       Dinesh        bike            1






