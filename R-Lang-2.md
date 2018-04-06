* data()	To see the list of pre-loaded data
* length(data.frame obj)	Returns number of columns in the data.frame object
* nrow(data.frame)	returns number of rows in data.frame 
* 	> nrow(myCars)
* 	[1] 32
* ncol(data.frame)	returns number of columns in data.frame
* 	> ncol(myCars)
* 	[1] 11


# SAMPLE DATA

	myCars = mtcars
	> class(myCars)
	[1] "data.frame"
	> 


	> myCars
						 mpg cyl  disp  hp drat    wt  qsec vs am gear carb
	Mazda RX4           21.0   6 160.0 110 3.90 2.620 16.46  0  1    4    4
	Mazda RX4 Wag       21.0   6 160.0 110 3.90 2.875 17.02  0  1    4    4
	Datsun 710          22.8   4 108.0  93 3.85 2.320 18.61  1  1    4    1
	Hornet 4 Drive      21.4   6 258.0 110 3.08 3.215 19.44  1  0    3    1
	Hornet Sportabout   18.7   8 360.0 175 3.15 3.440 17.02  0  0    3    2
	Valiant             18.1   6 225.0 105 2.76 3.460 20.22  1  0    3    1
	Duster 360          14.3   8 360.0 245 3.21 3.570 15.84  0  0    3    4
	Merc 240D           24.4   4 146.7  62 3.69 3.190 20.00  1  0    4    2
	Merc 230            22.8   4 140.8  95 3.92 3.150 22.90  1  0    4    2
	Merc 280            19.2   6 167.6 123 3.92 3.440 18.30  1  0    4    4
	Merc 280C           17.8   6 167.6 123 3.92 3.440 18.90  1  0    4    4
	Merc 450SE          16.4   8 275.8 180 3.07 4.070 17.40  0  0    3    3
	Merc 450SL          17.3   8 275.8 180 3.07 3.730 17.60  0  0    3    3
	Merc 450SLC         15.2   8 275.8 180 3.07 3.780 18.00  0  0    3    3
	Cadillac Fleetwood  10.4   8 472.0 205 2.93 5.250 17.98  0  0    3    4
	Lincoln Continental 10.4   8 460.0 215 3.00 5.424 17.82  0  0    3    4
	Chrysler Imperial   14.7   8 440.0 230 3.23 5.345 17.42  0  0    3    4
	Fiat 128            32.4   4  78.7  66 4.08 2.200 19.47  1  1    4    1
	Honda Civic         30.4   4  75.7  52 4.93 1.615 18.52  1  1    4    2
	Toyota Corolla      33.9   4  71.1  65 4.22 1.835 19.90  1  1    4    1
	Toyota Corona       21.5   4 120.1  97 3.70 2.465 20.01  1  0    3    1
	Dodge Challenger    15.5   8 318.0 150 2.76 3.520 16.87  0  0    3    2
	AMC Javelin         15.2   8 304.0 150 3.15 3.435 17.30  0  0    3    2
	Camaro Z28          13.3   8 350.0 245 3.73 3.840 15.41  0  0    3    4
	Pontiac Firebird    19.2   8 400.0 175 3.08 3.845 17.05  0  0    3    2
	Fiat X1-9           27.3   4  79.0  66 4.08 1.935 18.90  1  1    4    1
	Porsche 914-2       26.0   4 120.3  91 4.43 2.140 16.70  0  1    5    2
	Lotus Europa        30.4   4  95.1 113 3.77 1.513 16.90  1  1    5    2
	Ford Pantera L      15.8   8 351.0 264 4.22 3.170 14.50  0  1    5    4
	Ferrari Dino        19.7   6 145.0 175 3.62 2.770 15.50  0  1    5    6
	Maserati Bora       15.0   8 301.0 335 3.54 3.570 14.60  0  1    5    8
	Volvo 142E          21.4   4 121.0 109 4.11 2.780 18.60  1  1    4    2
	> 


## #Number of ROWS in the data.frame object
	> nrow(myCars)
	[1] 32

## #Number of COLUMNS in the data.frame object
	> ncol(myCars)
	[1] 11
	> 


## #1 Print TOP 5 rows
	> myCars[1:5,]
					   mpg cyl disp  hp drat    wt  qsec vs am gear carb
	Mazda RX4         21.0   6  160 110 3.90 2.620 16.46  0  1    4    4
	Mazda RX4 Wag     21.0   6  160 110 3.90 2.875 17.02  0  1    4    4
	Datsun 710        22.8   4  108  93 3.85 2.320 18.61  1  1    4    1
	Hornet 4 Drive    21.4   6  258 110 3.08 3.215 19.44  1  0    3    1
	Hornet Sportabout 18.7   8  360 175 3.15 3.440 17.02  0  0    3    2
	> 

	> head(myCars)
					   mpg cyl disp  hp drat    wt  qsec vs am gear carb
	Mazda RX4         21.0   6  160 110 3.90 2.620 16.46  0  1    4    4
	Mazda RX4 Wag     21.0   6  160 110 3.90 2.875 17.02  0  1    4    4
	Datsun 710        22.8   4  108  93 3.85 2.320 18.61  1  1    4    1
	Hornet 4 Drive    21.4   6  258 110 3.08 3.215 19.44  1  0    3    1
	Hornet Sportabout 18.7   8  360 175 3.15 3.440 17.02  0  0    3    2
	Valiant           18.1   6  225 105 2.76 3.460 20.22  1  0    3    1
	> 


## #2 Print LAST 5 rows

	#cnt to store record count unsing nrow(). Cannot use nrow as parameter to data.frame as nrow is function type 
	> cnt=nrow(myCars)
	> cnt
	[1] 32
	> class(cnt)
	[1] "integer"


	> myCars[(cnt-5):cnt,]
					mpg cyl  disp  hp drat    wt qsec vs am gear carb
	Porsche 914-2  26.0   4 120.3  91 4.43 2.140 16.7  0  1    5    2
	Lotus Europa   30.4   4  95.1 113 3.77 1.513 16.9  1  1    5    2
	Ford Pantera L 15.8   8 351.0 264 4.22 3.170 14.5  0  1    5    4
	Ferrari Dino   19.7   6 145.0 175 3.62 2.770 15.5  0  1    5    6
	Maserati Bora  15.0   8 301.0 335 3.54 3.570 14.6  0  1    5    8
	Volvo 142E     21.4   4 121.0 109 4.11 2.780 18.6  1  1    4    2
	> 


	> myCars[cnt-5:cnt,]
						 mpg cyl  disp  hp drat    wt  qsec vs am gear carb
	Porsche 914-2       26.0   4 120.3  91 4.43 2.140 16.70  0  1    5    2
	Fiat X1-9           27.3   4  79.0  66 4.08 1.935 18.90  1  1    4    1
	Pontiac Firebird    19.2   8 400.0 175 3.08 3.845 17.05  0  0    3    2
	Camaro Z28          13.3   8 350.0 245 3.73 3.840 15.41  0  0    3    4
	AMC Javelin         15.2   8 304.0 150 3.15 3.435 17.30  0  0    3    2
	Dodge Challenger    15.5   8 318.0 150 2.76 3.520 16.87  0  0    3    2
	Toyota Corona       21.5   4 120.1  97 3.70 2.465 20.01  1  0    3    1
	Toyota Corolla      33.9   4  71.1  65 4.22 1.835 19.90  1  1    4    1
	Honda Civic         30.4   4  75.7  52 4.93 1.615 18.52  1  1    4    2
	Fiat 128            32.4   4  78.7  66 4.08 2.200 19.47  1  1    4    1
	Chrysler Imperial   14.7   8 440.0 230 3.23 5.345 17.42  0  0    3    4
	Lincoln Continental 10.4   8 460.0 215 3.00 5.424 17.82  0  0    3    4
	Cadillac Fleetwood  10.4   8 472.0 205 2.93 5.250 17.98  0  0    3    4
	Merc 450SLC         15.2   8 275.8 180 3.07 3.780 18.00  0  0    3    3
	Merc 450SL          17.3   8 275.8 180 3.07 3.730 17.60  0  0    3    3
	Merc 450SE          16.4   8 275.8 180 3.07 4.070 17.40  0  0    3    3
	Merc 280C           17.8   6 167.6 123 3.92 3.440 18.90  1  0    4    4
	Merc 280            19.2   6 167.6 123 3.92 3.440 18.30  1  0    4    4
	Merc 230            22.8   4 140.8  95 3.92 3.150 22.90  1  0    4    2
	Merc 240D           24.4   4 146.7  62 3.69 3.190 20.00  1  0    4    2
	Duster 360          14.3   8 360.0 245 3.21 3.570 15.84  0  0    3    4
	Valiant             18.1   6 225.0 105 2.76 3.460 20.22  1  0    3    1
	Hornet Sportabout   18.7   8 360.0 175 3.15 3.440 17.02  0  0    3    2
	Hornet 4 Drive      21.4   6 258.0 110 3.08 3.215 19.44  1  0    3    1
	Datsun 710          22.8   4 108.0  93 3.85 2.320 18.61  1  1    4    1
	Mazda RX4 Wag       21.0   6 160.0 110 3.90 2.875 17.02  0  1    4    4
	Mazda RX4           21.0   6 160.0 110 3.90 2.620 16.46  0  1    4    4
	> 


## #3 Print ODD rows
	> cnt=nrow(myCars)
	> cnt
	[1] 32
	> class(cnt)
	[1] "integer"


	> myCars[seq(1,cnt,2),]
						mpg cyl  disp  hp drat    wt  qsec vs am gear carb
	Mazda RX4          21.0   6 160.0 110 3.90 2.620 16.46  0  1    4    4
	Datsun 710         22.8   4 108.0  93 3.85 2.320 18.61  1  1    4    1
	Hornet Sportabout  18.7   8 360.0 175 3.15 3.440 17.02  0  0    3    2
	Duster 360         14.3   8 360.0 245 3.21 3.570 15.84  0  0    3    4
	Merc 230           22.8   4 140.8  95 3.92 3.150 22.90  1  0    4    2
	Merc 280C          17.8   6 167.6 123 3.92 3.440 18.90  1  0    4    4
	Merc 450SL         17.3   8 275.8 180 3.07 3.730 17.60  0  0    3    3
	Cadillac Fleetwood 10.4   8 472.0 205 2.93 5.250 17.98  0  0    3    4
	Chrysler Imperial  14.7   8 440.0 230 3.23 5.345 17.42  0  0    3    4
	Honda Civic        30.4   4  75.7  52 4.93 1.615 18.52  1  1    4    2
	Toyota Corona      21.5   4 120.1  97 3.70 2.465 20.01  1  0    3    1
	AMC Javelin        15.2   8 304.0 150 3.15 3.435 17.30  0  0    3    2
	Pontiac Firebird   19.2   8 400.0 175 3.08 3.845 17.05  0  0    3    2
	Porsche 914-2      26.0   4 120.3  91 4.43 2.140 16.70  0  1    5    2
	Ford Pantera L     15.8   8 351.0 264 4.22 3.170 14.50  0  1    5    4
	Maserati Bora      15.0   8 301.0 335 3.54 3.570 14.60  0  1    5    8


## #4 Print EVEN rows
	> cnt=nrow(myCars)
	> cnt
	[1] 32
	> class(cnt)
	[1] "integer"

	> myCars[seq(0,cnt,2),]
						 mpg cyl  disp  hp drat    wt  qsec vs am gear carb
	Mazda RX4 Wag       21.0   6 160.0 110 3.90 2.875 17.02  0  1    4    4
	Hornet 4 Drive      21.4   6 258.0 110 3.08 3.215 19.44  1  0    3    1
	Valiant             18.1   6 225.0 105 2.76 3.460 20.22  1  0    3    1
	Merc 240D           24.4   4 146.7  62 3.69 3.190 20.00  1  0    4    2
	Merc 280            19.2   6 167.6 123 3.92 3.440 18.30  1  0    4    4
	Merc 450SE          16.4   8 275.8 180 3.07 4.070 17.40  0  0    3    3
	Merc 450SLC         15.2   8 275.8 180 3.07 3.780 18.00  0  0    3    3
	Lincoln Continental 10.4   8 460.0 215 3.00 5.424 17.82  0  0    3    4
	Fiat 128            32.4   4  78.7  66 4.08 2.200 19.47  1  1    4    1
	Toyota Corolla      33.9   4  71.1  65 4.22 1.835 19.90  1  1    4    1
	Dodge Challenger    15.5   8 318.0 150 2.76 3.520 16.87  0  0    3    2
	Camaro Z28          13.3   8 350.0 245 3.73 3.840 15.41  0  0    3    4
	Fiat X1-9           27.3   4  79.0  66 4.08 1.935 18.90  1  1    4    1
	Lotus Europa        30.4   4  95.1 113 3.77 1.513 16.90  1  1    5    2
	Ferrari Dino        19.7   6 145.0 175 3.62 2.770 15.50  0  1    5    6
	Volvo 142E          21.4   4 121.0 109 4.11 2.780 18.60  1  1    4    2
	> 


## #5 Print ALL ODD columns
	> cntc=ncol(myCars)
	> cntc
	[1] 11
	> class(cnt1)
	[1] "integer"

	> myCars[1:5,seq(1,cntc,2)]
					   mpg disp drat  qsec am carb
	Mazda RX4         21.0  160 3.90 16.46  1    4
	Mazda RX4 Wag     21.0  160 3.90 17.02  1    4
	Datsun 710        22.8  108 3.85 18.61  1    1
	Hornet 4 Drive    21.4  258 3.08 19.44  0    1
	Hornet Sportabout 18.7  360 3.15 17.02  0    2


## #6 Print ALL EVEN columns
	> cntc=ncol(myCars)
	> cntc
	[1] 11
	> class(cnt1)
	[1] "integer"

	> myCars[1:5,seq(0,cntc,2)]
					  cyl  hp    wt vs gear
	Mazda RX4           6 110 2.620  0    4
	Mazda RX4 Wag       6 110 2.875  0    4
	Datsun 710          4  93 2.320  1    4
	Hornet 4 Drive      6 110 3.215  1    3
	Hornet Sportabout   8 175 3.440  0    3

## #7 Print only those rows where disp > 200
	> myCars[myCars$disp>200,]
						 mpg cyl  disp  hp drat    wt  qsec vs am gear carb
	Hornet 4 Drive      21.4   6 258.0 110 3.08 3.215 19.44  1  0    3    1
	Hornet Sportabout   18.7   8 360.0 175 3.15 3.440 17.02  0  0    3    2
	Valiant             18.1   6 225.0 105 2.76 3.460 20.22  1  0    3    1
	Duster 360          14.3   8 360.0 245 3.21 3.570 15.84  0  0    3    4
	Merc 450SE          16.4   8 275.8 180 3.07 4.070 17.40  0  0    3    3
	Merc 450SL          17.3   8 275.8 180 3.07 3.730 17.60  0  0    3    3
	Merc 450SLC         15.2   8 275.8 180 3.07 3.780 18.00  0  0    3    3
	Cadillac Fleetwood  10.4   8 472.0 205 2.93 5.250 17.98  0  0    3    4
	Lincoln Continental 10.4   8 460.0 215 3.00 5.424 17.82  0  0    3    4
	Chrysler Imperial   14.7   8 440.0 230 3.23 5.345 17.42  0  0    3    4
	Dodge Challenger    15.5   8 318.0 150 2.76 3.520 16.87  0  0    3    2
	AMC Javelin         15.2   8 304.0 150 3.15 3.435 17.30  0  0    3    2
	Camaro Z28          13.3   8 350.0 245 3.73 3.840 15.41  0  0    3    4
	Pontiac Firebird    19.2   8 400.0 175 3.08 3.845 17.05  0  0    3    2
	Ford Pantera L      15.8   8 351.0 264 4.22 3.170 14.50  0  1    5    4
	Maserati Bora       15.0   8 301.0 335 3.54 3.570 14.60  0  1    5    8
	> 

## #8 Print only  those records where car has 8 cylendars
	> myCars[myCars$cyl==8,]
						 mpg cyl  disp  hp drat    wt  qsec vs am gear carb
	Hornet Sportabout   18.7   8 360.0 175 3.15 3.440 17.02  0  0    3    2
	Duster 360          14.3   8 360.0 245 3.21 3.570 15.84  0  0    3    4
	Merc 450SE          16.4   8 275.8 180 3.07 4.070 17.40  0  0    3    3
	Merc 450SL          17.3   8 275.8 180 3.07 3.730 17.60  0  0    3    3
	Merc 450SLC         15.2   8 275.8 180 3.07 3.780 18.00  0  0    3    3
	Cadillac Fleetwood  10.4   8 472.0 205 2.93 5.250 17.98  0  0    3    4
	Lincoln Continental 10.4   8 460.0 215 3.00 5.424 17.82  0  0    3    4
	Chrysler Imperial   14.7   8 440.0 230 3.23 5.345 17.42  0  0    3    4
	Dodge Challenger    15.5   8 318.0 150 2.76 3.520 16.87  0  0    3    2
	AMC Javelin         15.2   8 304.0 150 3.15 3.435 17.30  0  0    3    2
	Camaro Z28          13.3   8 350.0 245 3.73 3.840 15.41  0  0    3    4
	Pontiac Firebird    19.2   8 400.0 175 3.08 3.845 17.05  0  0    3    2
	Ford Pantera L      15.8   8 351.0 264 4.22 3.170 14.50  0  1    5    4
	Maserati Bora       15.0   8 301.0 335 3.54 3.570 14.60  0  1    5    8
	> 

## #9 Print only those records where megs > 30 and gear = 4
	> myCars[myCars$mpg>30 & myCars$gear==4,]
					mpg cyl disp hp drat    wt  qsec vs am gear carb
	Fiat 128       32.4   4 78.7 66 4.08 2.200 19.47  1  1    4    1
	Honda Civic    30.4   4 75.7 52 4.93 1.615 18.52  1  1    4    2
	Toyota Corolla 33.9   4 71.1 65 4.22 1.835 19.90  1  1    4    1
	> 

	> myCars[myCars$mpg>30 | myCars$gear==4,]
					mpg cyl  disp  hp drat    wt  qsec vs am gear carb
	Mazda RX4      21.0   6 160.0 110 3.90 2.620 16.46  0  1    4    4
	Mazda RX4 Wag  21.0   6 160.0 110 3.90 2.875 17.02  0  1    4    4
	Datsun 710     22.8   4 108.0  93 3.85 2.320 18.61  1  1    4    1
	Merc 240D      24.4   4 146.7  62 3.69 3.190 20.00  1  0    4    2
	Merc 230       22.8   4 140.8  95 3.92 3.150 22.90  1  0    4    2
	Merc 280       19.2   6 167.6 123 3.92 3.440 18.30  1  0    4    4
	Merc 280C      17.8   6 167.6 123 3.92 3.440 18.90  1  0    4    4
	Fiat 128       32.4   4  78.7  66 4.08 2.200 19.47  1  1    4    1
	Honda Civic    30.4   4  75.7  52 4.93 1.615 18.52  1  1    4    2
	Toyota Corolla 33.9   4  71.1  65 4.22 1.835 19.90  1  1    4    1
	Fiat X1-9      27.3   4  79.0  66 4.08 1.935 18.90  1  1    4    1
	Lotus Europa   30.4   4  95.1 113 3.77 1.513 16.90  1  1    5    2
	Volvo 142E     21.4   4 121.0 109 4.11 2.780 18.60  1  1    4    2
	> 


