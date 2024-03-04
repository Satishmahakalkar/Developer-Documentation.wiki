# EXTERNAL TASKS FOR EXECUTIONS-:
## TITLE-: MAIL TEMPLATES-:
## SOURCE-: Stallion/Accounts/googlesheet.py-:
### Description-: 
    1.This class is designed to edit Google sheet.
    2.This code provides a starting point for editing data in Google Sheets but its missing some essential parts to make it functional.
    3.This code is used to create an instance of the 'Google Sheet Edit' class, which can be used to update data in a google sheet using the google 
      sheets. 
      API.
    4.This methods retrieve data from Google Sheets, update it, and execute multiple requests. This class is used for retrieving and updating data from 
      Google Sheets.
    5.This methods allow for the manipulation of data within a google sheet, including appending, clearing, adding, and retrieving data.
    6.The class leverages asynchronous programming paradigms, which enable concurrent execution of tasks and improve efficiency, particularly when 
      dealing with multiple requests.
    7.The first method appends a list of values to a specified google sheet, while the second method updates the "SotEditFuturesPrices" sheet in the 
      googlesheet with the current futures prices of instruments.
    8.This method updates the "HTH Comparison" sheet in the google sheet with shadow potions data from an Excel file.
    9.The 'append_shadow_mtms' method calculates mark-to-market (MTM) values for shadow positions and appends them to the google sheet.
   10.The 'restore_shadow_postions' method within the 'GoogleSheetEdit' class iterates through active non-hedge accounts and retrieves data from the 
      google sheet for each account.