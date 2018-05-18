`dfcreditriskfulldata=read.csv("C:/Users/chandrabhushan.j/OneDrive - Synechron Inc/Chandra/Notes/R-Lang/creditRiskData.csv")`
`head(dfcreditriskfulldata)`
`sampleindexcrrisk=sample(1:nrow(dfcreditriskfulldata),size=0.7*nrow(dfcreditriskfulldata),replace=FALSE)`
`dfcrisktrain=dfcreditriskfulldata[sampleindexcrrisk,]`
`dim(dfcrisktrain)`
`dfcrisktest=dfcreditriskfulldata[-sampleindexcrrisk,]`
`dim(dfcrisktest)`

`LogReg=glm(GoodCredit~.,data=dfcrisktrain, family=binomial)`
`summary(LogReg)`

`dfcrisktrain$GCP=predict(LogReg, newdata=dfcrisktrain, type="response")`
`head(dfcrisktrain)`

`dfcrisktrain$GCPpredicted=ifelse((dfcrisktrain$GCP>0.6),1,0)`
`head(dfcrisktrain)`

`#convert the yes/no to 1/0`
`dfcrisktrain$GCPpredicted=as.numeric(as.factor(dfcrisktrain$GCPpredicted))-1`

`#Confusion Table`
`cTable=table(dfcrisktrain$GoodCredit,dfcrisktrain$GCPpredicted)`

`recallN=(cTable[1,1])/(cTable[1,1]+cTable[1,2])`
`#return recallN`

`recallY=(cTable[2,2])/(cTable[2,2]+cTable[2,1])`
`#return recallY`

`precisionN=(cTable[1,1])/(cTable[1,1]+cTable[2,1])`
`# return precisionN`

`precisionY=(cTable[2,2])/(cTable[2,2]+cTable[1,2])`
`# return precisionY`

`f1N=(2*(recallN*precisionN))/(recallN+precisionN)`
`#return f1N`

`f1Y=(2*(recallY*precisionY))/(recallY+precisionY)`
`#return f1Y`

