Matt's code
# imported james's csv file containing all instate information 
instatenh <- read.csv("Instate.csv")
 
#next selceted coluemns needed for question: "driver_gender", "violation", and "stop_outcome" 
   nh_male_female<- select(instatenh, driver_gender,violation,stop_outcome)
   
#filtered for any offense containg speeedind and exclude missing values (used "grep")
h_male_female_speed <- nh_male_female[grep("Speeding",nh_male_female$violation),]
nh_male_female_speedinvert <- 
temp <-nh_male_female_speed[grep("Summons",nh_male_female_speed$stop_outcome, invert = TRUE),]

#A new table was created called nh_male_female_inverted to contain the new values 
temp <- filter(nh_male_female_speedinvert,driver_gender=="M" |driver_gender=="F" )
male_v_female <- temp

#bar bgrrah displayinv wanring vs tickets in percent, labeled s1. 
#required "scales" packages 
s1 <- ggplot(male_v_female, aes(x=stop_outcome,fill = stop_outcome))+geom_bar(aes(y = (..count..)/sum(..count..)))+scale_y_continuous(labels = percent)
s1 <- s1 + ylab("Percent")
s1 <- s1 + xlab("Outcome of Stop")
s1 <- s1 +labs(fill = "Outcome")
s1 <- s1 + ggtitle("% of Stop Outcome of Entire Male/Female Population")
s1 <- s1 + geom_text(aes(y = ((..count..)/sum(..count..)), label = scales::percent((..count..)/sum(..count..))), stat = "count", vjust = -0.25)

#filtered to habe only males in table and femlaes in another 
male <- filter(nh_male_female_speedinvert,driver_gender=="M")
female <- filter(nh_male_female_speedinvert,driver_gender=="F" )

#male graph 
bm <- ggplot(male, aes(x=stop_outcome,fill = stop_outcome))+geom_bar(aes(y = (..count..)/sum(..count..)))+scale_y_continuous(labels = percent)
bm <- bm + ylab("Percent")
bm <- bm + xlab("Outcome of Stop")
bm <- bm + ggtitle("% Of Male Outcome Result")
bm <- bm + labs(fill = "Outcome")
bm <- bm + scale_fill_manual(values = c("red", "blue"))
bm <- bm + geom_text(aes(y = ((..count..)/sum(..count..)), label = scales::percent((..count..)/su
#female graph
bf <- ggplot(female, aes(x=stop_outcome,fill = stop_outcome))+geom_bar(aes(y = (..count..)/sum(..count..)))+scale_y_continuous(labels = percent)
bf <- bf+ ylab("Percent")
bf <- bf + labs(fill = "Outcome")
bf <- bf + xlab("Outcome of stop")
bf <- bf + xlab("Outcome of stop")
bf <- bf + scale_fill_manual(values = c("red", "blue"))
bf <- bf + geom_text(aes(y = ((..count..)/sum(..count..)), label = scales::percent((..count..)/sum(..count..))), stat = "count", vjust = -0.25)

