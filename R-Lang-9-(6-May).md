6 May 2018

### [DEFINE MODEL USING medv and lstat]

	> BostonRegModel=lm(medv~rm + lstat, data=Boston)
	> BostonRegModel
	Call:
	lm(formula = medv ~ rm + lstat, data = Boston)

	Coefficients:
	(Intercept)           rm        lstat  
		-1.3583       5.0948      -0.6424  

	> predict(BostonRegModel, Boston)

	> B1$predmedv=predict(BostonRegModel, Boston)
	> B1

	> summary(BostonRegModel)

	Call: //FORMULA USED TO CREATE REGRESSION 
	lm(formula = medv ~ ., data = Boston)

	Residuals: //GIVES MIN, MAX OF THE DIFFERENCE OF MEDV VS PREDMEDV (THIS DONE INTERNALLY )
		Min      1Q  Median      3Q     Max 
	-15.595  -2.730  -0.518   1.777  26.199 

	Coefficients:
				  Estimate Std. Error t value Pr(>|t|)    
	(Intercept)  3.646e+01  5.103e+00   7.144 3.28e-12 *** //MORE THE STAR BETTER AND SIGNIFICANT
	crim        -1.080e-01  3.286e-02  -3.287 0.001087 ** 
	zn           4.642e-02  1.373e-02   3.382 0.000778 ***
	indus        2.056e-02  6.150e-02   0.334 0.738288    
	chas         2.687e+00  8.616e-01   3.118 0.001925 ** 
	nox         -1.777e+01  3.820e+00  -4.651 4.25e-06 ***
	rm           3.810e+00  4.179e-01   9.116  < 2e-16 ***
	age          6.922e-04  1.321e-02   0.052 0.958229    
	dis         -1.476e+00  1.995e-01  -7.398 6.01e-13 ***
	rad          3.060e-01  6.635e-02   4.613 5.07e-06 ***
	tax         -1.233e-02  3.760e-03  -3.280 0.001112 ** 
	ptratio     -9.527e-01  1.308e-01  -7.283 1.31e-12 ***
	black        9.312e-03  2.686e-03   3.467 0.000573 ***
	lstat       -5.248e-01  5.072e-02 -10.347  < 2e-16 ***
	---
	Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

	Residual standard error: 4.745 on 492 degrees of freedom
	Multiple R-squared:  0.7406,    Adjusted R-squared:  0.7338 
	F-statistic: 108.1 on 13 and 492 DF,  p-value: < 2.2e-16


	> BostonRegMOdel=lm(medv~.,data=Boston)
	> BostonRegModel

	Call:
	lm(formula = medv ~ rm + lstat, data = Boston)

	Coefficients:
	(Intercept)           rm        lstat  
		-1.3583       5.0948      -0.6424  


### [DEFINE MODEL WITH ALL COLUMNS]

	> BostonRegModel=lm(medv~.,data=Boston)
	> BostonRegModel

	Call:
	lm(formula = medv ~ ., data = Boston)

	Coefficients:
	(Intercept)         crim           zn        indus         chas          nox           rm          age          dis          rad          tax      ptratio  
	  3.646e+01   -1.080e-01    4.642e-02    2.056e-02    2.687e+00   -1.777e+01    3.810e+00    6.922e-04   -1.476e+00    3.060e-01   -1.233e-02   -9.527e-01  
		  black        lstat  
	  9.312e-03   -5.248e-01  

	> summary(BostonRegModel)

	Call:
	lm(formula = medv ~ ., data = Boston)

	Residuals:
		Min      1Q  Median      3Q     Max 
	-15.595  -2.730  -0.518   1.777  26.199 

	Coefficients:
				  Estimate Std. Error t value Pr(>|t|)    
	(Intercept)  3.646e+01  5.103e+00   7.144 3.28e-12 ***
	crim        -1.080e-01  3.286e-02  -3.287 0.001087 ** 
	zn           4.642e-02  1.373e-02   3.382 0.000778 ***
	indus        2.056e-02  6.150e-02   0.334 0.738288    
	chas         2.687e+00  8.616e-01   3.118 0.001925 ** 
	nox         -1.777e+01  3.820e+00  -4.651 4.25e-06 ***
	rm           3.810e+00  4.179e-01   9.116  < 2e-16 ***
	age          6.922e-04  1.321e-02   0.052 0.958229    
	dis         -1.476e+00  1.995e-01  -7.398 6.01e-13 ***
	rad          3.060e-01  6.635e-02   4.613 5.07e-06 ***
	tax         -1.233e-02  3.760e-03  -3.280 0.001112 ** 
	ptratio     -9.527e-01  1.308e-01  -7.283 1.31e-12 ***
	black        9.312e-03  2.686e-03   3.467 0.000573 ***
	lstat       -5.248e-01  5.072e-02 -10.347  < 2e-16 ***
	---
	Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

	Residual standard error: 4.745 on 492 degrees of freedom
	Multiple R-squared:  0.7406,    Adjusted R-squared:  0.7338 
	F-statistic: 108.1 on 13 and 492 DF,  p-value: < 2.2e-16

	> BostonRegModel=lm(medv~.,data=B1)
	> summary(BostonRegModel)

	Call:
	lm(formula = medv ~ ., data = B1)

	Residuals:
		Min      1Q  Median      3Q     Max 
	-15.595  -2.730  -0.518   1.777  26.199 

	Coefficients:
				  Estimate Std. Error t value Pr(>|t|)    
	(Intercept)  3.646e+01  5.103e+00   7.144 3.28e-12 ***
	crim        -1.080e-01  3.286e-02  -3.287 0.001087 ** 
	zn           4.642e-02  1.373e-02   3.382 0.000778 ***
	indus        2.056e-02  6.150e-02   0.334 0.738288    
	chas         2.687e+00  8.616e-01   3.118 0.001925 ** 
	nox         -1.777e+01  3.820e+00  -4.651 4.25e-06 ***
	rm           3.810e+00  4.179e-01   9.116  < 2e-16 ***
	age          6.922e-04  1.321e-02   0.052 0.958229    
	dis         -1.476e+00  1.995e-01  -7.398 6.01e-13 ***
	rad          3.060e-01  6.635e-02   4.613 5.07e-06 ***
	tax         -1.233e-02  3.760e-03  -3.280 0.001112 ** 
	ptratio     -9.527e-01  1.308e-01  -7.283 1.31e-12 ***
	black        9.312e-03  2.686e-03   3.467 0.000573 ***
	lstat       -5.248e-01  5.072e-02 -10.347  < 2e-16 ***
	---
	Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

	Residual standard error: 4.745 on 492 degrees of freedom
	Multiple R-squared:  0.7406,    Adjusted R-squared:  0.7338 
	F-statistic: 108.1 on 13 and 492 DF,  p-value: < 2.2e-16

	> BostonRegModel

	Call:
	lm(formula = medv ~ ., data = B1)

	Coefficients:
	(Intercept)         crim           zn        indus         chas          nox           rm          age          dis          rad          tax      ptratio  
	  3.646e+01   -1.080e-01    4.642e-02    2.056e-02    2.687e+00   -1.777e+01    3.810e+00    6.922e-04   -1.476e+00    3.060e-01   -1.233e-02   -9.527e-01  
		  black        lstat  
	  9.312e-03   -5.248e-01  

	> BostonRegModel=lm(medv~. -indus -age, data=B1)
	> summary(BostonRegModel)

	Call:
	lm(formula = medv ~ . - indus - age, data = B1)

	Residuals:
		 Min       1Q   Median       3Q      Max 
	-15.5984  -2.7386  -0.5046   1.7273  26.2373 

	Coefficients:
				  Estimate Std. Error t value Pr(>|t|)    
	(Intercept)  36.341145   5.067492   7.171 2.73e-12 ***
	crim         -0.108413   0.032779  -3.307 0.001010 ** 
	zn            0.045845   0.013523   3.390 0.000754 ***
	chas          2.718716   0.854240   3.183 0.001551 ** 
	nox         -17.376023   3.535243  -4.915 1.21e-06 ***
	rm            3.801579   0.406316   9.356  < 2e-16 ***
	dis          -1.492711   0.185731  -8.037 6.84e-15 ***
	rad           0.299608   0.063402   4.726 3.00e-06 ***
	tax          -0.011778   0.003372  -3.493 0.000521 ***
	ptratio      -0.946525   0.129066  -7.334 9.24e-13 ***
	black         0.009291   0.002674   3.475 0.000557 ***
	lstat        -0.522553   0.047424 -11.019  < 2e-16 ***
	---
	Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

	Residual standard error: 4.736 on 494 degrees of freedom
	Multiple R-squared:  0.7406,    Adjusted R-squared:  0.7348 
	F-statistic: 128.2 on 11 and 494 DF,  p-value: < 2.2e-16

### [DATA SAMPLE]

	> sampleIndex=sample(1:nrow(Boston),size=0.7*nrow(Boston),replace=FALSE) 
	> BostonTraining=Boston[sampleIndex, ]
	> sampleIndex
	  [1] 287 278 402 347 419 378 130 229  64   9 161 231  48 120 108 388 212 260 304 100 406  54 422  99  84 305 189 433 277 213 121 448  34  24   2  89 259
	 [38] 134 397 434 341 138 415 156 460 216 352 463 113  85  69 451 453 492 392 371 348 356 128 217 317  43 102 500 385 313  92 127 408 314 379 465 249 474
	 [75] 389   1 424 242 206 182 191 459 324 432 296   4 368 148 232 462 493 154 372  12  87  16 133 292 410 443 310  18 199  96  67 309 395  78 230 452 478

	> BostonTestin=Boston[-sampleIndex, ]
	> dim(BostonTraining)
	[1] 354  14
	> dim(BostonTestin)
	[1] 152  14
	> BostonRegModel=lm(medv~. -indus -age, data=BostonTraining)
	> BostonTraining$predmedv=predict(BostonRegModel, BostonTraining)
	> BostonTestin$premedv=predict(BostonRegModel, BostonTestin)
	> B2=BostonTraining
	> B3=BostonTestin
	> B2$APE=(abs(B2$medv-B2$predmedv)/B2$medv)*100
	> print(paste("Training Accuracy i s:",100-mean(B2$APE)))
	[1] "Training Accuracy i s: 82.5144880103395"
	> B3$APE=(abs(B3$medv-B3$predmedv)/B3$medv)*100
	Error in `$<-.data.frame`(`*tmp*`, APE, value = numeric(0)) : 
	  replacement has 0 rows, data has 152

	> B3$APE=(abs(B3$medv-B3$predmedv)/B3$medv)*100
	Error in `$<-.data.frame`(`*tmp*`, APE, value = numeric(0)) : 
	  replacement has 0 rows, data has 152
	> dim(B3)
	[1] 152  15
	> str(B3)
	'data.frame':   152 obs. of  15 variables:
	 $ crim   : num  0.0299 0.0883 0.7258 0.6719 0.9558 ...
	 $ zn     : num  0 12.5 0 0 0 0 0 0 75 0 ...
	 $ indus  : num  2.18 7.87 8.14 8.14 8.14 8.14 8.14 5.96 2.95 6.91 ...
	 $ chas   : int  0 0 0 0 0 0 0 0 0 0 ...
	 $ nox    : num  0.458 0.524 0.538 0.538 0.538 0.538 0.538 0.499 0.428 0.448 ...
	 $ rm     : num  6.43 6.01 5.73 5.81 6.05 ...
	 $ age    : num  58.7 66.6 69.5 90.3 88.8 87.3 100 30.2 21.8 2.9 ...
	 $ dis    : num  6.06 5.56 3.8 4.68 4.45 ...
	 $ rad    : int  3 5 4 4 4 4 4 5 3 3 ...
	 $ tax    : num  222 311 307 307 307 307 307 279 252 233 ...
	 $ ptratio: num  18.7 15.2 21 21 21 21 21 19.2 18.3 17.9 ...
	 $ black  : num  394 396 391 377 306 ...
	 $ lstat  : num  5.21 12.43 11.28 14.81 17.28 ...
	 $ medv   : num  28.7 22.9 18.2 16.6 14.8 21 14.5 24.7 30.8 26.6 ...
	 $ premedv: num  25.4 22.7 18.8 15.9 15.2 ...
	> B3$APE=(abs(B3$medv-B3$premedv)/B3$medv)*100
	> print(paste("Test Accuracy is:",100-mean(B3$APE)))
	[1] "Test Accuracy is: 85.6217949452768"
	> print(paste("Training Accuracy i s:",100-mean(B2$APE)))
	[1] "Training Accuracy i s: 82.5144880103395"
	> dim(B3)
	[1] 152  16
	> dim(B2)
	[1] 354  16
	> str(B2)
	'data.frame':   354 obs. of  16 variables:
	 $ crim    : num  0.0197 0.0613 14.2362 0.0616 73.5341 ...
	 $ zn      : num  80 40 0 0 0 0 0 0 25 12.5 ...
	 $ indus   : num  1.76 6.41 18.1 4.39 18.1 ...
	 $ chas    : int  0 1 0 0 0 0 0 0 0 0 ...
	 $ nox     : num  0.385 0.447 0.693 0.442 0.679 0.671 0.624 0.504 0.453 0.524 ...
	 $ rm      : num  6.23 6.83 6.34 5.9 5.96 ...
	 $ age     : num  31.5 27.6 100 52.3 100 98.8 94.7 17 43.4 100 ...
	 $ dis     : num  9.09 4.86 1.57 8.01 1.8 ...
	 $ rad     : int  1 4 24 3 24 24 4 8 8 5 ...
	 $ tax     : num  241 254 666 352 666 666 437 307 284 311 ...
	 $ ptratio : num  18.2 17.6 20.2 18.8 20.2 20.2 21.2 17.4 19.7 15.2 ...
	 $ black   : num  341.6 393.4 396.9 364.6 16.4 ...
	 $ lstat   : num  12.93 4.16 20.32 12.67 20.62 ...
	 $ medv    : num  20.1 33.1 7.2 17.2 8.8 13.3 14.3 46.7 25 16.5 ...
	 $ predmedv: num  20.51 35.7 17.61 14.86 6.21 ...
	 $ APE     : num  2.04 7.85 144.58 13.61 29.47 ...
	> 


	> sampleIndex=sample(1:nrow(Boston),size=0.7*nrow(Boston),replace=FALSE) 
	> BostonTraining=Boston[sampleIndex, ]
	> sampleIndex
	  [1] 287 278 402 347 419 378 130 229  64   9 161 231  48 120 108 388 212 260 304 100 406  54 422  99  84 305 189 433 277 213 121 448  34  24   2  89 259
	 [38] 134 397 434 341 138 415 156 460 216 352 463 113  85  69 451 453 492 392 371 348 356 128 217 317  43 102 500 385 313  92 127 408 314 379 465 249 474

	 
	> BostonTestin=Boston[-sampleIndex, ]
	> dim(BostonTraining)
	[1] 354  14
	> dim(BostonTestin)
	[1] 152  14
	> BostonRegModel=lm(medv~. -indus -age, data=BostonTraining)
	> BostonTraining$predmedv=predict(BostonRegModel, BostonTraining)
	> BostonTestin$premedv=predict(BostonRegModel, BostonTestin)
	> B2=BostonTraining
	> B3=BostonTestin
	> B2$APE=(abs(B2$medv-B2$predmedv)/B2$medv)*100
	> print(paste("Training Accuracy i s:",100-mean(B2$APE)))
	[1] "Training Accuracy i s: 82.5144880103395"
	> B3$APE=(abs(B3$medv-B3$predmedv)/B3$medv)*100
	Error in `$<-.data.frame`(`*tmp*`, APE, value = numeric(0)) : 
	  replacement has 0 rows, data has 152
	> B3
			crim    zn indus chas    nox    rm   age     dis rad tax ptratio  black lstat medv   premedv
	6    0.02985   0.0  2.18    0 0.4580 6.430  58.7  6.0622   3 222    18.7 394.12  5.21 28.7 25.420229
	7    0.08829  12.5  7.87    0 0.5240 6.012  66.6  5.5605   5 311    15.2 395.60 12.43 22.9 22.749489
	20   0.72580   0.0  8.14    0 0.5380 5.727  69.5  3.7965   4 307    21.0 390.95 11.28 18.2 18.814991
	27   0.67191   0.0  8.14    0 0.5380 5.813  90.3  4.6820   4 307    21.0 376.88 14.81 16.6 15.854236

	> B3$APE=(abs(B3$medv-B3$predmedv)/B3$medv)*100
	Error in `$<-.data.frame`(`*tmp*`, APE, value = numeric(0)) : 
	  replacement has 0 rows, data has 152
	> dim(B3)
	[1] 152  15
	> str(B3)
	'data.frame':   152 obs. of  15 variables:
	 $ crim   : num  0.0299 0.0883 0.7258 0.6719 0.9558 ...
	 $ zn     : num  0 12.5 0 0 0 0 0 0 75 0 ...
	 $ indus  : num  2.18 7.87 8.14 8.14 8.14 8.14 8.14 5.96 2.95 6.91 ...
	 $ chas   : int  0 0 0 0 0 0 0 0 0 0 ...
	 $ nox    : num  0.458 0.524 0.538 0.538 0.538 0.538 0.538 0.499 0.428 0.448 ...
	 $ rm     : num  6.43 6.01 5.73 5.81 6.05 ...
	 $ age    : num  58.7 66.6 69.5 90.3 88.8 87.3 100 30.2 21.8 2.9 ...
	 $ dis    : num  6.06 5.56 3.8 4.68 4.45 ...
	 $ rad    : int  3 5 4 4 4 4 4 5 3 3 ...
	 $ tax    : num  222 311 307 307 307 307 307 279 252 233 ...
	 $ ptratio: num  18.7 15.2 21 21 21 21 21 19.2 18.3 17.9 ...
	 $ black  : num  394 396 391 377 306 ...
	 $ lstat  : num  5.21 12.43 11.28 14.81 17.28 ...
	 $ medv   : num  28.7 22.9 18.2 16.6 14.8 21 14.5 24.7 30.8 26.6 ...
	 $ premedv: num  25.4 22.7 18.8 15.9 15.2 ...
	> B3$APE=(abs(B3$medv-B3$premedv)/B3$medv)*100
	> print(paste("Test Accuracy is:",100-mean(B3$APE)))
	[1] "Test Accuracy is: 85.6217949452768"
	> print(paste("Training Accuracy i s:",100-mean(B2$APE)))
	[1] "Training Accuracy i s: 82.5144880103395"
	> dim(B3)
	[1] 152  16
	> dim(B2)
	[1] 354  16
	> str(B2)
	'data.frame':   354 obs. of  16 variables:
	 $ crim    : num  0.0197 0.0613 14.2362 0.0616 73.5341 ...
	 $ zn      : num  80 40 0 0 0 0 0 0 25 12.5 ...
	 $ indus   : num  1.76 6.41 18.1 4.39 18.1 ...
	 $ chas    : int  0 1 0 0 0 0 0 0 0 0 ...
	 $ nox     : num  0.385 0.447 0.693 0.442 0.679 0.671 0.624 0.504 0.453 0.524 ...
	 $ rm      : num  6.23 6.83 6.34 5.9 5.96 ...
	 $ age     : num  31.5 27.6 100 52.3 100 98.8 94.7 17 43.4 100 ...
	 $ dis     : num  9.09 4.86 1.57 8.01 1.8 ...
	 $ rad     : int  1 4 24 3 24 24 4 8 8 5 ...
	 $ tax     : num  241 254 666 352 666 666 437 307 284 311 ...
	 $ ptratio : num  18.2 17.6 20.2 18.8 20.2 20.2 21.2 17.4 19.7 15.2 ...
	 $ black   : num  341.6 393.4 396.9 364.6 16.4 ...
	 $ lstat   : num  12.93 4.16 20.32 12.67 20.62 ...
	 $ medv    : num  20.1 33.1 7.2 17.2 8.8 13.3 14.3 46.7 25 16.5 ...
	 $ predmedv: num  20.51 35.7 17.61 14.86 6.21 ...
	 $ APE     : num  2.04 7.85 144.58 13.61 29.47 ...
	> sampleIndex=sample(1:nrow(Boston),size=0.75*nrow(Boston),replace=FALSE) 
	> BostonTraining=Boston[sampleIndex, ]
	> BostonTesting=Boston[-sampleIndex, ]
	> sampleIndex=sample(1:nrow(Boston),size=0.7*nrow(Boston),replace=FALSE) 

