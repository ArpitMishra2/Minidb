INSERT INTO employee VALUES "101", "Aman", "HR"
MiniDB > INSERT INTO employee VALUES "102", "Arpit", "IT"
MiniDB > INSERT INTO employee VALUES "103", "Anuj", "Finance"
MiniDB > INSERT INTO employee VALUES "104", "Alice", "IT"

SHOW ALL

SELECT * FROM employee WHERE Department = "IT"

UPDATE employee SET Department = "R&D" WHERE Name = "Arpit"

DELETE FROM employee WHERE EmpID = "103"

EXIT

---> currently working on some more features like deleting the table and other advance sql queries like joins etc.
---> if we open a invalid table then it will just show the empty table so that it could also be improved
 