Ejercicios 4 y 5 — Regresión
Ejercicio 4
The data set Leinhardt in the R package car has data on per capita income and mortality rate from several countries. Use the R commands install.packages("car") to install the package, the command library(car) to make the package available to the current R session, and the command x=Leinhardt$income; y=Leinhardt$Infant to set the income values and mortality rates in the R objects x and y, respectively.

(a) Construct the (x, y) and (log(x), log(y)) scatterplots. Which scatterplot suggests a linear relationship?

Note: Cases with missing values are omitted when plotting.

(b) Fit the simple linear regression model to the set of variables whose scatterplot suggests a linear relationship and give the estimated regression line.

(c) Use the estimated regression line from part (b) to predict the infant mortality rate of a country with per capita income of 1400.
Ejercicio 5
The file BacteriaDeath.txt has simulated data on bacteria deaths over time. Import the time and bacteria counts into the R objects t and y, respectively.

(a) Construct the (t, y) and (t, log(y)) scatterplots. Which scatterplot suggests a linear relationship?

(b) Construct a predictive equation for the bacteria count Y at time t.