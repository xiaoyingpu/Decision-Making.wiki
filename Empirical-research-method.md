## Empirical research methods for Human Computer Interaction

Scale of measurement: from crude to sophisticated

- Nominal
- Ordinal
- Interval
- Ratio


Internal validity

- To what extent does the effects observed due to the test conditions
- Stats:
    - Diff in the mean is due to test conditions?
    - Variances are due to participant differences?
    - Other sources of variance controlled? Randomized?

External validity

- Applicable / generalizable to other people and situations?
- Participants representable?
- test environment / experimental procedures representative of real world situation?

Tradeoff between internal and external validity

- Real-world -> relaxed -> less controlled

Answering research questions:

- Conduct user study
- for each test condition, do stats
- Four questions
    - Difference exists?
    - Difference large / small?
    - * Statistically significant? or by chance? -> analysis of variance, anova
    - Practical significance?

Null hypothesis

- A statement that assumes no difference
- Seeks to reject the null hypothesis
- Experimental research does not prove things
- -> give evidence instead

Analysis of Variance

- Determine: difference between the means

( def significant “difference observed is due to test conditions”)
( def standard deviation “square root of the variance”)
( def p-value “probability that the difference in the mean is due to chance”)
( def degree of freedom ?)

( def F-value ?????)

Reporting an F-statistic
     There was a significant effect of [independent va] on [dependent var] ( F = , p < 0.05)

????

Post Hoc Comparisons

- Significant F-test -> at least one mean is different from at least one other mean
- -> use pair-wise comparison

User study

- Participants divided into groups
- Handout to participants

Terminologies

- Participant ~ specifically in the experiment
    - User: general discussion
    - Report selection criteria and give relevant demographic info or prior experience
    - How many: same number as similar research
- Independent variable (test conditions)
    - factor: test condition (level)
- Dependent variable (measured behaviors)
    - Time, speed, accuracy, …..
    - Wobbles: customized dependent variable
- Control variable
    - might influence a dependent variable but not under investigation
    - -> make them control variables
    - lighting, bg noise, age, gender, first language, experience level, handedness…..
    - but too many control variables make the experiment less generalizable
- Random variable
    - Some variables should be allowed to vary randomly
    - Bad: variability introduced
    - Good: Results are more generalizable
- Confounding variable
    - (def Varies systematically with an independent variable)
- Within subjects / between subjects
    - ~ administrating levels of a factor
    - Repeated measure == within subjects
    - Advantage of within subjects: variance due to pre-disposition should be the same
    - Advantage of between subjects: avoids interference effects
- Counterbalancing
    - Compensate the performance improvement overtime
    - Use different order of administration for each group
- Latin square
- Succinct statement of design
    - 3 * 2 repeated-measures design
        - First factor: three levels
        - Second factor: two levels
        - -> 6 test conditions in total
    - Both factors are repeated measures; all participants tested on all conditions

Method

- Participants
- Apparatus
- Procedure
- Design

~ a Java package for anova?