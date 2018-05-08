### [shiny] free library for charts and graphs

	x=c(10,20,30,40,50)
	> y=c(100,200,300,400,500)
	> plot(x,y)
	> plot(y,x)
	> plot(x,y)
	> y=c(100,200,300,400,500,600)
	> plot(x,y)
	Error in xy.coords(x, y, xlabel, ylabel, log) : 
	  'x' and 'y' lengths differ
	> y=c(100,200,300,400,500)
	> plot(x,y)
	> 



	pch => ploting character
	cex => magnificaton size of the plotting character

	> plot(x, y, main=" Plot of X,Y", xlab="X-axis", ylab="Y-axis", pch=1,cex=1,col="red") 
	> plot(x, y, main=" Plot of X,Y", xlab="X-axis", ylab="Y-axis", pch=1,cex=2,col="red") 


Set the backgrpund of the graph
	par(bg="red")

	plot(x, y, main=" Plot of X,Y", xlab="X-axis", ylab="Y-axis", pch=1,cex=2,col="red")


	lines(x,y, lwd=2, col="green")
	or 
	plot(x, y, main=" Plot of X, Y", xlab="X-axis (x label)", ylab="Y-axis (y label)", sub="sub title", type="l") 


2x2 chart
	par(mfrow=c(2,2))
	> plot(x, y, main=" Plot of X, Y", xlab="X-axis (x label)", ylab="Y-axis (y label)", sub="sub title", type="l") 
	> plot(x, y, main=" Plot of X, Y", xlab="X-axis (x label)", ylab="Y-axis (y label)", sub="sub title") 
	> plot(x, y, main=" Plot of X, Y", xlab="X-axis (x label)", ylab="Y-axis (y label)", pch="*") 
	> plot(x, y, main=" Plot of X, Y", xlab="X-axis (x label)", ylab="Y-axis (y label)", pch="@") 
	> 

	> plot(mtcars$hp,mtcars$mpg)
	> plot(mtcars$disp,mtcars$mpg)


### Scatter Plot - against 2 continues variables
	plot(mtcars$disp,mtcars$hp)
	plot(mtcars[,c("mpg","hp","disp")])
	
### Histogram Plot - single parameter - distribution in the whole data
	hist(mtcars$mpg)

Barplot

	> barplot(table(mtcars$cyl),col=rainbow(2))
	> barplot(table(mtcars$cyl),col=rainbow(3))
	> barplot(table(mtcars$gear),col=rainbow(3))
	> barplot(height=table(mtcars$gear),col=rainbow(3))


	Stackbar chart (beside = true)
	Group bar chart (beside = true)




	> count1=table(mtcars$vs, mtcars$gear) 
	> count1
   
		 3  4  5
	  0 12  2  4
	  1  3 10  1
	> barplot(height=count1,col=rainbow(7), xlab='Number of Gears',  ylab='Composition of VS', legend=c('Vs=0','Vs=1'), beside=FALSE) 
	> barplot(height=count1,col=rainbow(7), xlab='Number of Gears',  ylab='Composition of VS', legend=c('Vs=0','Vs=1'), beside=TRUE) 
	> barplot(height=count1,col=rainbow(7), xlab='Number of Gears',  ylab='Composition of VS', legend=c('Vs=0','Vs=1'), beside=FALSE) 
	> slices=c(10, 12,4, 16, 8) 
	> CountryLables=c("US", "UK", "Australia", "Germany", "France") 
	> pie(slices, labels = CountryLables, main="Pie Chart of Countries") 
	> pie(slices, labels = CountryLables, main="Pie Chart of Countries", col=rainbow(7)) 
	> CountryLables=paste(CountryLables,slices)
	> pie(slices, labels = CountryLables, main="Pie Chart of Countries", col=rainbow(7)) 
	> plot(mtcars$cyl,mtcars$mpg)
	>  boxplot(mpg~cyl,data=mtcars, main="Car Milage Data", xlab="Number of Cylinders", ylab="Miles Per Gallon",col=rainbow(7)) 
	> boxplot(mpg~cyl,data=mtcars, main="Car Milage Data", xlab="Number of Cylinders", ylab="Miles Per Gallon",col=rainbow(7)) 
	> 



Median - 
Tail
viscers
outlier


