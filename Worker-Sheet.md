# Worker Sheet
![](https://github.com/revant/images/blob/master/WorkerSheet.png)

 - **Date:** Enter Date
 - **Project:** Select Project [fieldtype: Link]
 - **Working Hours:** Input Working hours for the Date (TODO: set Default Working Hours form "Worker Sheet Settings")
 - **Worker Attendance:** Child Table "Worker Sheet Attendance"
 - **Other Worker Expenses:** Additional Expenses Done [Currency]
 - **Daily Wages:** [Read-Only] Calculated if Row of Worker Attendance is checked for Is Daily Paid
 - **Total Wages:** [Read-Only] Summation of Hourly Rate x Working Hours from Worker Attendance Child Table
 - **Outstanding Wages:** [Read-Only] Total Wages - Daily Wages