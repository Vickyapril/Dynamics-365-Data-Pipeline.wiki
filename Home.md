Welcome to the Dynamics-365-Data-Pipeline wiki!
The mission is to develop a Python class to design a data pipeline from the Dynamics 365 App integrated in Azure Active directory and export it into SQL Server.

# Steps involved in the Pipeline 

* Register the App in the Azure Active directory and establish a working state 
* With the help of Python MSAL library create an API to get the CRM Data.
* Integrate SQL Server with the CRM data source.
* The CRM data is in JSON format , parse it into a structured and cleaned data with help of Python Pandas.
* With the SQL Alchemy we can import/export the cleaned data  into RDBMS (SQL Server).
