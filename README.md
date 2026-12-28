## Missing Female HoH

We use [SECC 2011 data](https://github.com/in-rolls/secc) to describe female heads of household (HoH) by [inferred last name](https://github.com/appeler/outkast) and by SC/ST/Other. The original description mentions 14 states. The input file and state counts needed to verify that coverage are unavailable here.

Of 140,194,821 input rows, 109,186,081 remain after requiring an alphabetic last name of at least two characters and excluding birth years below 1900 or above 1993. These comparisons retain missing birth years. The name restrictions apply even to the overall results.

Among retained rows with recorded gender, about 11.7% have a female HoH (11.63% to 12.05% across social categories). Average age, calculated as 2011 minus recorded birth year, is about 54.1 years for female heads and 47.3 for male heads.

For the last-name analysis, we keep names with more than 1,000 retained rows. The female share among rows with recorded gender in this subset is 11.4%. Each name with recorded gender contributes equally to the percentiles. The earlier calculation omitted zero shares when a gender was absent. The percentiles need to be recomputed from the input file.

### Analysis

* [Python notebook](female_hoh.ipynb)

### Authors

Suriyan Laohaprapanon and Gaurav Sood
