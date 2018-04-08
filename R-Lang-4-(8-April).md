PACKAGES
XLConnect
XLSreadwrite
openxlsx

	# to install a package
	install.package("readxl")

	# to load the package
	library(readxl)
	
	# Once loaded all the function can be access
	> ?readxl
	starting httpd help server ... done
	> 
	
	> MyCarsXL=read_excel("C:/MyData/R/R-Datasets/MyCarsExcel.xlsx")
	> MyCarsXL
	# A tibble: 32 x 12
	   X__1         mpg   cyl  disp    hp  drat    wt  qsec    vs    am  gear  carb
	   <chr>      <dbl> <dbl> <dbl> <dbl> <dbl> <dbl> <dbl> <dbl> <dbl> <dbl> <dbl>
	 1 Mazda RX4   21.0    6.  160.  110.  3.90  2.62  16.5    0.    1.    4.    4.
	 2 Mazda RX4~  21.0    6.  160.  110.  3.90  2.88  17.0    0.    1.    4.    4.
	 3 Datsun 710  22.8    4.  108.   93.  3.85  2.32  18.6    1.    1.    4.    1.
	 4 Hornet 4 ~  21.4    6.  258.  110.  3.08  3.22  19.4    1.    0.    3.    1.
	 5 Hornet Sp~  18.7    8.  360.  175.  3.15  3.44  17.0    0.    0.    3.    2.
	 6 Valiant     18.1    6.  225.  105.  2.76  3.46  20.2    1.    0.    3.    1.
	 7 Duster 360  14.3    8.  360.  245.  3.21  3.57  15.8    0.    0.    3.    4.
	 8 Merc 240D   24.4    4.  147.   62.  3.69  3.19  20.0    1.    0.    4.    2.
	 9 Merc 230    22.8    4.  141.   95.  3.92  3.15  22.9    1.    0.    4.    2.
	10 Merc 280    19.2    6.  168.  123.  3.92  3.44  18.3    1.    0.    4.    4.
	# ... with 22 more rows
	> 
	> class(MyCarsXL)
	[1] "tbl_df"     "tbl"        "data.frame"
	> MyCarsXL=data.frame(MyCarsXL)
	> class(MyCarsXL)
	[1] "data.frame"
	> 

# A tibble ? => new data format => you dumb go find and update information


=======================================

DATA FROM DATABASE


R (Package) => DRIVER(ODBC) => DB (Oracle,SQL)

RODBS - Package to access Oracle, SQL Server
Rhadoop - Package to access hadoop

ORACLE Command to unlock hr schema
alter user hr identified by hr account unlock



Install Packages "RODBC"

	> install.packages("RODBC")
	Installing package into ‘C:/Users/Mau/Documents/R/win-library/3.4’
	(as ‘lib’ is unspecified)
	--- Please select a CRAN mirror for use in this session ---
	trying URL 'https://stat.ethz.ch/CRAN/bin/windows/contrib/3.4/RODBC_1.3-15.zip'
	Content type 'application/zip' length 831635 bytes (812 KB)
	downloaded 812 KB

	package ‘RODBC’ successfully unpacked and MD5 sums checked

	The downloaded binary packages are in
			C:\Users\Mau\AppData\Local\Temp\RtmpINZdHd\downloaded_packages
	> 

	> install.packages("RODBC")> library(RODBC)
	Warning message:
	package ‘RODBC’ was built under R version 3.4.1 
	> 

# this is done on 32 bit version of R
> library(RODBC)
Warning message:
package ‘RODBC’ was built under R version 3.4.1 
> channel = odbcConnect(dsn="XE", uid="hr", pwd="hr")
> sqlTables(channel,schema="HR")
  TABLE_CAT TABLE_SCHEM       TABLE_NAME TABLE_TYPE REMARKS
1      <NA>          HR        COUNTRIES      TABLE    <NA>
2      <NA>          HR      DEPARTMENTS      TABLE    <NA>
3      <NA>          HR        EMPLOYEES      TABLE    <NA>
4      <NA>          HR             JOBS      TABLE    <NA>
5      <NA>          HR      JOB_HISTORY      TABLE    <NA>
6      <NA>          HR        LOCATIONS      TABLE    <NA>
7      <NA>          HR          REGIONS      TABLE    <NA>
8      <NA>          HR EMP_DETAILS_VIEW       VIEW    <NA>
> 


=======================================

IF CONDITION


	> if (2>1){)
	Error: unexpected ')' in "if (2>1){)"
	> if (2>1){
	+ print("Hello R!")
	+ }
	[1] "Hello R!"
	> 

	> if (2<1){
	+ print("Hello R!")
	+ }
	> if (2<1){
	+ print("Hello R!")
	+ } else {
	+ print("Bye R!")
	+ }
	[1] "Bye R!"
	> 


IF does not work with VECTOR it holds more than one values of TRUE AND FALSE	
	> if(MyCars$mpg>20){
	+ print("Hello R!")
	+ } else {
	+ print("Bye R!")
	+ }
	[1] "Hello R!"
	Warning message:
	In if (MyCars$mpg > 20) { :
	  the condition has length > 1 and only the first element will be used
	> 


	IFELSE(condition, if true, if false)

	> ifelse(2>1,100,20)
	[1] 100


	> ifelse(MyCars1$mpg>20,"HatchBack","SUV")
	 [1] "HatchBack" "HatchBack" "HatchBack" "HatchBack" "SUV"       "SUV"       "SUV"       "HatchBack" "HatchBack" "SUV"       "SUV"      
	[12] "SUV"       "SUV"       "SUV"       "SUV"       "SUV"       "SUV"       "HatchBack" "HatchBack" "HatchBack" "HatchBack" "SUV"      
	[23] "SUV"       "SUV"       "SUV"       "HatchBack" "HatchBack" "HatchBack" "SUV"       "SUV"       "SUV"       "HatchBack"
	> 


	> MyCars1$CarType=ifelse(MyCars1$mpg>20,"HatchBack","SUV")
	> MyCars1
						 mpg cyl  disp  hp drat    wt  qsec vs am gear carb   CarType
	Mazda RX4           21.0   6 160.0 110 3.90 2.620 16.46  0  1    4    4 HatchBack
	Mazda RX4 Wag       21.0   6 160.0 110 3.90 2.875 17.02  0  1    4    4 HatchBack
	Datsun 710          22.8   4 108.0  93 3.85 2.320 18.61  1  1    4    1 HatchBack
	Hornet 4 Drive      21.4   6 258.0 110 3.08 3.215 19.44  1  0    3    1 HatchBack
	Hornet Sportabout   18.7   8 360.0 175 3.15 3.440 17.02  0  0    3    2       SUV
	Valiant             18.1   6 225.0 105 2.76 3.460 20.22  1  0    3    1       SUV
	Duster 360          14.3   8 360.0 245 3.21 3.570 15.84  0  0    3    4       SUV
	...


WHILE LOOP
	> i=0
	> while(i<5){
	+ print(paste("this is the loop number",i))
	+ i=i+1 }
	[1] "this is the loop number 0"
	[1] "this is the loop number 1"
	[1] "this is the loop number 2"
	[1] "this is the loop number 3"
	[1] "this is the loop number 4"
	> 


SERIAL AND PARALLEL PROCESSION

	> x=c(1:20)
	> x
	 [1]  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20

# SERIAL Example
	> sqrt(x)
	 [1] 1.000000 1.414214 1.732051 2.000000 2.236068 2.449490 2.645751 2.828427 3.000000 3.162278 3.316625 3.464102 3.605551 3.741657 3.872983
	[16] 4.000000 4.123106 4.242641 4.358899 4.472136

# PARALLEL Example
	> sapply(x,sqrt)
	 [1] 1.000000 1.414214 1.732051 2.000000 2.236068 2.449490 2.645751 2.828427 3.000000 3.162278 3.316625 3.464102 3.605551 3.741657 3.872983
	[16] 4.000000 4.123106 4.242641 4.358899 4.472136
	> 



