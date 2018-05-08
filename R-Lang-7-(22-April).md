### A. [SAMPLING THEORY]
Not all can be tested. Random selection of few of them represents the whole population

	> SampleWithR=sample(1:nrow(Orange),size=10,replace=TRUE) 
	> SampleWithR
	 [1]  8 21 34 15 16  8 19 26 10 13
	> SampleWithR=sample(1:nrow(Orange),size=10,replace=TRUE) 
	> SampleWithR
	 [1]  8 24 13  7 26 16 29 23  3 27
	> SampleWithR=sample(1:nrow(Orange),size=10,replace=FALSE) 
	> SampleWithR
	 [1] 35 31 21  9 13 19 28 23 32 24
	> SampleWithR=sample(1:nrow(Orange),size=10,replace=FALSE) 
	> SampleWithR
	 [1] 16 19  7 23 20 25 18 29  3 15
	> ?sample
	starting httpd help server ... done
	> SampleWithR=sample(1:nrow(Orange),size=10,replace=TRUE) 
	> SampleWithoutR=sample(1:nrow(Orange),size=10,replace=FALSE) 
	> SampleWithR
	 [1] 24 22  1 33 32 32 15  8  3 16
	> SampleWithoutR
	 [1] 29 21 31 33 24  9 22 19 11 18
	> Mysample=Orange[SampleWithR,]
	> Mysample
		 Tree  age circumference
	24      4  664           112
	22      4  118            32
	1       1  118            30
	33      5 1231           142
	32      5 1004           125
	32.1    5 1004           125
	15      3  118            30
	8       2  118            33
	3       1  664            87
	16      3  484            51
	> 


### B. [Stratified Sampling ] sample every category with defined proportion

	> install.packages("sampling")
	Installing package into ‘C:/Users/Mau/Documents/R/win-library/3.4’
	(as ‘lib’ is unspecified)
	--- Please select a CRAN mirror for use in this session ---
	also installing the dependency ‘lpSolve’

	trying URL 'https://stat.ethz.ch/CRAN/bin/windows/contrib/3.4/lpSolve_5.6.13.zip'
	Content type 'application/zip' length 733314 bytes (716 KB)
	downloaded 716 KB

	trying URL 'https://stat.ethz.ch/CRAN/bin/windows/contrib/3.4/sampling_2.8.zip'
	Content type 'application/zip' length 789797 bytes (771 KB)
	downloaded 771 KB

	package ‘lpSolve’ successfully unpacked and MD5 sums checked
	package ‘sampling’ successfully unpacked and MD5 sums checked

	The downloaded binary packages are in
			C:\Users\Mau\AppData\Local\Temp\Rtmp0SP2Dq\downloaded_packages
	> library(sampling)
	Warning message:
	package ‘sampling’ was built under R version 3.4.4 

	> StratifiedSample=strata(data=Orange,stratanames=c("Tree"),size=c(1,1,2,1,3),method="srs wor")
	Error in strata(data = Orange, stratanames = c("Tree"), size = c(1, 1,  : 
	  the method name is not in the list
	> StratifiedSample=strata(data=Orange,stratanames=c("Tree"),size=c(1,1,2,1,3),method="srswor")
	> StratifiedSample
	   Tree ID_unit      Prob Stratum
	5     1       5 0.1428571       1
	9     2       9 0.1428571       2
	19    3      19 0.2857143       3
	21    3      21 0.2857143       3
	24    4      24 0.1428571       4
	30    5      30 0.4285714       5
	32    5      32 0.4285714       5
	33    5      33 0.4285714       5
	> 

Strata => group

	strata(data=Orange,stratanames=c("Tree"),size=c(1,1,2,1,3),method="srswor")

	strataname => columns to sample
	size => no of records to pick from each category
	method => simple random sampling without replacement

	ID_Unit => row 
	prob => 


### [Hypothesis Testing]

Step 1. H.(NULL Hypothesis) => Defining/assuming something is true => u(v)=1mm^3

Step 2. Ha (Alternate Hypothesis) => if H. is not true  => u(v)!=1mm^3 (two tailed test) covering both possibilities it can be more or less

Step 3. Define Acceptable Error Tolerance/threshold (alpha-value) e.g. 5% range (.95 - 1 - 1.05) also calles as Confident 

Step 4. Perform test and measure probability value 

Step 5. Accept or Reject H. based on P_value



### [Probability]
P(head) = 1/2
P(dice) = 1/6
P(dice even) = 3/6
P(4,6) = 2/6


if P_value < 0.05, Reject H.
if P_value > 0.05, Accept H.


Type 1: H. was actually true but rejected
Type 2: H. was actually false but accepted


