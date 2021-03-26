Wilcoxon Mann Whitney implemented in Frontiers, Moreno-Pino et. al. 2021

```
#install.packages("ggsignif", type="win.binary") 
#install.packages("ggpubr", type="win.binary")
#install.packages("tidyverse")
#install.packages("ggplot2")
#install.packages("dplyr")

library("ggplot2")
library("ggpubr")
library("tidyverse")
library("rstatix")

test <- read.delim(file = "rm_syst.txt", row.names = 1)

#formatear data frame de los datos

my_data <- data.frame( 
  group = rep(c(test$style)),
    adapt = c(test$TA)
)
#test de homocedasticidad (varianza sea igual en los dos grupos)
#p-value greater than 0.05, indicating that there is no significant difference between the group variances
fligner.test(my_data$adapt ~ my_data$group , my_data)


#obtener info de los datos x categorias

library(dplyr)
group_by(my_data, group) %>%
  summarise(
    count = n(),
    median = median(adapt, na.rm = TRUE),
    IQR = IQR(adapt, na.rm = TRUE)
  )


#Here are the distributions of the grades by sex (using {ggplot2}):
  

library("ggpubr")

gbox<- ggboxplot(my_data, x = "group", y = "adapt", 
          color = "group", palette = c("#00AFBB", "#E7B800"),
          ylab = "gene number", xlab = "Groups")
gbox

#Determinar la distribución normal de los datos
#value of the Shapiro-Wilk Test is greater than 0.05, the data is normal.

shapiro.test(subset(test, test$style == "Associated")$Restriction)
shapiro.test(subset(test, test$style == "free")$Restriction)

#Confirmacion visual de la distribución normal de los datos

hist(subset(test, test$style == "Associated")$Restriction,
     main = "Adapt genes in genome",
     xlab = "Number of Genes"
)
hist(subset(test, test$style == "free")$Restriction,
     main = "Adapt genes in genome",
     xlab = "Number of Genes"
)

res <- wilcox.test(adapt ~ group, data = my_data,
                   exact = FALSE, alternative = "two.sided",conf.int=0.95)
res
res$p.value

res.less <- wilcox.test(adapt ~ group, data = my_data,
                   exact = FALSE, alternative = "less",conf.int=0.95)
res.less
res.less$p.value

res.greater <- wilcox.test(adapt ~ group, data = my_data,
                        exact = FALSE, alternative = "greater",conf.int=0.95)
res.greater
res.greater$p.value

#install.packages('coin')
library("coin")

wilcox_effsize(data = my_data,
  adapt ~ group, paired = FALSE)


#The r value varies from 0 to close to 1. 
#The interpretation values for r commonly in published litterature 
#and on the internet are: 0.10 - < 0.3 (small effect)
#0.30 - < 0.5 (moderate effect) and >= 0.5 (large effect).



####





####

```