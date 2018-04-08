
> MyCars[c(1,10,15),c(2,5,7)]
                   cyl drat  qsec
Mazda RX4            6 3.90 16.46
Merc 280             6 3.92 18.30
Cadillac Fleetwood   8 2.93 17.98
> 

Only Gear Column
	MyCars[,10]
	MyCars[,c('gear','mpg')]
	MyCars[,'gear']==3 OR MyCars$gear==3

	> v1=c(1:3)
	> v2=c(1:6)

	> v1
	[1] 1 2 3
	> v2
	[1] 1 2 3 4 5 6

	> v1+v1
	[1] 2 4 6

	> v2+v2
	[1]  2  4  6  8 10 12

	> v1+v2
	[1] 2 4 6 5 7 9

	> v2=c(1:7)
	> v1+v2
	[1] 2 4 6 5 7 9 8
	Warning message:
	In v1 + v2 :
	  longer object length is not a multiple of shorter object length
	> 

TYPE CONVERSION

1. Explicit
	as.factor
	as.character
	as.numeric

2. Implicit
	c(1,'a') => converts to character
	c(TRUE,100) => converts to number



	
DATE
	> print (sys.date)
	Error in print(sys.date) : object 'sys.date' not found
	> print (Sys.date)
	Error in print(Sys.date) : object 'Sys.date' not found
	> print (Sys.Date)
	function () 
	as.Date(as.POSIXlt(Sys.time()))
	<bytecode: 0x000000002b99a068>
	<environment: namespace:base>
	> Today=Sys.DAte()
	Error in Sys.DAte() : could not find function "Sys.DAte"
	> Today=Sys.Date()
	> Today
	[1] "2018-04-07"
	> class(Today)
	[1] "Date"
	> Dealine=as.Date("2018-04-20")
	> Deadline
	Error: object 'Deadline' not found
	> Dealine
	[1] "2018-04-20"
	> class(Dealine)
	[1] "Date"
	> Today>Dealine
	[1] FALSE
	> Dealine-Today
	Time difference of 13 days


====================================
FORMULA
weight ~ Exercise + Diet
here Exercise and Diet is not defined


	> myFormula=weight~Exercise+Diet
	> class(myFormula)
	[1] "formula"


	weightModel=lmweight~Exercise+Diet,data=wtData


====================================

DATA EXPLORATION

Commands to explore the data
	class(MyCars)
		> class(MyCars)
		[1] "data.frame"

	str(iris)
		> str(iris)
		'data.frame':   150 obs. of  5 variables:
		 $ Sepal.Length: num  5.1 4.9 4.7 4.6 5 5.4 4.6 5 4.4 4.9 ...
		 $ Sepal.Width : num  3.5 3 3.2 3.1 3.6 3.9 3.4 3.4 2.9 3.1 ...
		 $ Petal.Length: num  1.4 1.4 1.3 1.5 1.4 1.7 1.4 1.5 1.4 1.5 ...
		 $ Petal.Width : num  0.2 0.2 0.2 0.2 0.2 0.4 0.3 0.2 0.2 0.1 ...
		 $ Species     : Factor w/ 3 levels "setosa","versicolor",..: 1 1 1 1 1 1 1 1 1 1 ...
		> 
		=> data frame object with 150 records and 5 columns
		=> Column names, data type and sample data

		> str(VehicleDetails)
		'data.frame':   5 obs. of  4 variables:
		 $ OwnerId      : num  101 102 103 104 105
		 $ OwnerName    : Factor w/ 5 levels "Gita","Ram","Ramesh",..: 2 4 5 1 3
		 $ FactorVehicle: Factor w/ 2 levels "Bike","Car": 2 1 1 2 1
		 $ VehicleCount : num  2 1 2 3 2
		> 

	summary() - more details about data frame object
		> summary(iris)
		  Sepal.Length    Sepal.Width     Petal.Length    Petal.Width          Species  
		 Min.   :4.300   Min.   :2.000   Min.   :1.000   Min.   :0.100   setosa    :50  
		 1st Qu.:5.100   1st Qu.:2.800   1st Qu.:1.600   1st Qu.:0.300   versicolor:50  
		 Median :5.800   Median :3.000   Median :4.350   Median :1.300   virginica :50  
		 Mean   :5.843   Mean   :3.057   Mean   :3.758   Mean   :1.199                  
		 3rd Qu.:6.400   3rd Qu.:3.300   3rd Qu.:5.100   3rd Qu.:1.800                  
		 Max.   :7.900   Max.   :4.400   Max.   :6.900   Max.   :2.500                  
		> 
		=>min value, 
		
	head()
		> head(iris)
		  Sepal.Length Sepal.Width Petal.Length Petal.Width Species
		1          5.1         3.5          1.4         0.2  setosa
		2          4.9         3.0          1.4         0.2  setosa
		3          4.7         3.2          1.3         0.2  setosa
		4          4.6         3.1          1.5         0.2  setosa
		5          5.0         3.6          1.4         0.2  setosa
		6          5.4         3.9          1.7         0.4  setosa
		> 
		
		> head(iris,10)
		   Sepal.Length Sepal.Width Petal.Length Petal.Width Species
		1           5.1         3.5          1.4         0.2  setosa
		2           4.9         3.0          1.4         0.2  setosa
		3           4.7         3.2          1.3         0.2  setosa
		4           4.6         3.1          1.5         0.2  setosa
		5           5.0         3.6          1.4         0.2  setosa
		6           5.4         3.9          1.7         0.4  setosa
		7           4.6         3.4          1.4         0.3  setosa
		8           5.0         3.4          1.5         0.2  setosa
		9           4.4         2.9          1.4         0.2  setosa
		10          4.9         3.1          1.5         0.1  setosa
		> 
	tail()
	
		> tail(iris)
			Sepal.Length Sepal.Width Petal.Length Petal.Width   Species
		145          6.7         3.3          5.7         2.5 virginica
		146          6.7         3.0          5.2         2.3 virginica
		147          6.3         2.5          5.0         1.9 virginica
		148          6.5         3.0          5.2         2.0 virginica
		149          6.2         3.4          5.4         2.3 virginica
		150          5.9         3.0          5.1         1.8 virginica
		> 
	
	dim(iris)
	
		> dim(iris)
		[1] 150   5
	nrow()
	
		> nrow(iris)
		[1] 150
	ncol()
		> ncol(iris)
		[1] 5
	
	names()
		> names(iris)
		[1] "Sepal.Length" "Sepal.Width"  "Petal.Length" "Petal.Width"  "Species"     
		> 
	
	colnames()
		> colnames(iris)
		[1] "Sepal.Length" "Sepal.Width"  "Petal.Length" "Petal.Width"  "Species"     
	
	rownames()
		> rownames(iris)
		  [1] "1"   "2"   "3"   "4"   "5"   "6"   "7"   "8"   "9"   "10"  "11"  "12"  "13"  "14"  "15"  "16"  "17"  "18"  "19" 
		 [20] "20"  "21"  "22"  "23"  "24"  "25"  "26"  "27"  "28"  "29"  "30"  "31"  "32"  "33"  "34"  "35"  "36"  "37"  "38" 
		 [39] "39"  "40"  "41"  "42"  "43"  "44"  "45"  "46"  "47"  "48"  "49"  "50"  "51"  "52"  "53"  "54"  "55"  "56"  "57" 
		 [58] "58"  "59"  "60"  "61"  "62"  "63"  "64"  "65"  "66"  "67"  "68"  "69"  "70"  "71"  "72"  "73"  "74"  "75"  "76" 
		 [77] "77"  "78"  "79"  "80"  "81"  "82"  "83"  "84"  "85"  "86"  "87"  "88"  "89"  "90"  "91"  "92"  "93"  "94"  "95" 
		 [96] "96"  "97"  "98"  "99"  "100" "101" "102" "103" "104" "105" "106" "107" "108" "109" "110" "111" "112" "113" "114"
		[115] "115" "116" "117" "118" "119" "120" "121" "122" "123" "124" "125" "126" "127" "128" "129" "130" "131" "132" "133"
		[134] "134" "135" "136" "137" "138" "139" "140" "141" "142" "143" "144" "145" "146" "147" "148" "149" "150"
		> 	

		> rownames(MyCars)
		 [1] "Mazda RX4"           "Mazda RX4 Wag"       "Datsun 710"          "Hornet 4 Drive"      "Hornet Sportabout"  
		 [6] "Valiant"             "Duster 360"          "Merc 240D"           "Merc 230"            "Merc 280"           
		[11] "Merc 280C"           "Merc 450SE"          "Merc 450SL"          "Merc 450SLC"         "Cadillac Fleetwood" 
		[16] "Lincoln Continental" "Chrysler Imperial"   "Fiat 128"            "Honda Civic"         "Toyota Corolla"     
		[21] "Toyota Corona"       "Dodge Challenger"    "AMC Javelin"         "Camaro Z28"          "Pontiac Firebird"   
		[26] "Fiat X1-9"           "Porsche 914-2"       "Lotus Europa"        "Ford Pantera L"      "Ferrari Dino"       
		[31] "Maserati Bora"       "Volvo 142E"         
		> 
	
	length()
		> nrow(iris$Species)
		NULL
		=> works only in 2 dimensional

		> length(iris$Species)
		[1] 150
		=> works with single dimension

	nchar()
		> nchar("hello")
		[1] 5
		> 


DATA IMPORT / EXPORT

Text 
CSV, Excel
Oracle, SQL Servier
Hadoop (Rhadoop)

	read.table()
	
		read.table("C:/MyData/R/R-Datasets/Text1.txt", header=T,sep=" ")
		> read.table("C:/MyData/R/R-Datasets/Text1.txt", header=T,sep=" ")
		  Gender Age Exp Col1 Col2 Col3
		1   Male  27   1    8    0    0
		2 Female  29   3   14    5   10
		3 Female  34   2   10    3    3
		4   Male  35   2  112    4    8
		5 Female  36   4   16    3    7
		6   Male  21   1    5    0    0
		7   Male  25   2    9    2    1
		8 Female  21   1    4    2    6

	read.fwf() - Fixed Width Format
		read.fwf("C:/MyData/R/R-Datasets/Text_FWF.txt",header=F,width=c(13,6,3,2))
		> read.fwf("C:/MyData/R/R-Datasets/Text_FWF.txt",header=F,width=c(13,6,3,2))
					 V1     V2 V3 V4
		1 Bird Feeder   LG088   3 20
		2 Glass Mugs    SB082   6 10
		3 Glass Tray    BQ049  12 NA
		4 Padded Hngrs  MN256  15 20
		5 Jewelry Box   AJ498   0 12
		6 Red Apron     AQ072   9  1
		> 

		=> V1, V2 - as there was no header hence default header is created to 

	readLines("") - create character vector
		> maa=readLines("C:/MyData/R/R-Datasets/Text_FWF.txt")
		> maa
		[1] "Bird Feeder  LG088 3  20" "Glass Mugs   SB082 6  10" "Glass Tray   BQ049 12   " "Padded Hngrs MN256 15 20"
		[5] "Jewelry Box  AJ498 0  12" "Red Apron    AQ072 9  1 "
		> 

	write.csv() => 	write data from data frame object to csv file
		> write.csv(MyCars,"C:/MyData/R/R-Datasets/MyCars.csv")
	
	read.csv() => read the csv file
		> read.csv("C:/MyData/R/R-Datasets/MyCars.csv")
							 X  mpg cyl  disp  hp drat    wt  qsec vs am gear carb
		1            Mazda RX4 21.0   6 160.0 110 3.90 2.620 16.46  0  1    4    4
		2        Mazda RX4 Wag 21.0   6 160.0 110 3.90 2.875 17.02  0  1    4    4
		3           Datsun 710 22.8   4 108.0  93 3.85 2.320 18.61  1  1    4    1
