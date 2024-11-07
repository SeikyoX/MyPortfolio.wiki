# Question
You are an analyst for a market research firm and have been given access to an excel workbook (“ECA_data.xlsx”) containing one spreadsheet. The spreadsheet contains profiling information of customers surveyed at a range of shopping malls in Singapore. Specifically, the six columns of data in the spreadsheet are as follows:

| **Column**    | **Description**                                             |
|---------------|-------------------------------------------------------------|
| mall          | Name of shopping mall                                       |
| store         | Name of store                                               |
| citizenship   | Citizenship status of survey respondent                     |
| age           | Age (in years) of survey respondent                         |
| gender        | Gender of survey respondent                                 |
| race          | Race of survey respondent                                   |

Each row of data describes one unique respondent in this survey. In total, there were 5,838 respondents who participated in this survey.

Create an R program to read in the shopper_profile MySQL table and store it as an R data.frame, and create a single visual (containing multiple plots) that shows the similarities and differences of shopper profiles across the different shopping malls in the dataset. In addition to the code, you should also include a screenshot of the visual as well as a writeup (in 250 words or less) of what you have discovered about the shopper profiles for the different malls.