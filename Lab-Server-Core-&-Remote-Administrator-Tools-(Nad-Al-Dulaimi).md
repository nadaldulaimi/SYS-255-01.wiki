<img width="1995" height="870" alt="image" src="https://github.com/user-attachments/assets/65944a6f-75e7-4977-a719-d99ed5c58259" />

<img width="1992" height="870" alt="image" src="https://github.com/user-attachments/assets/a81ab779-899c-4cef-9139-33c137fcce0a" />


Step 1: Open Group Policy -> Group Policy Management

Step 2: Create a new GPO

Step 3: Name it whatever, GPO Map Sales Drive

Step 4: Right click on the newely named GPO and click "edit."

Step 5: Navigate to the following, User Configuration -> Preferences -> Windows Settings -> Drive Maps

Step 6: Right click on "Drive Maps," select "New," and then click on "Mapped Drive."

Step 7: On the General tab, Action: Update, Location: \\FS01\Sales or \\fs01-yourname\Sales, Reconnect: check the box, Label: Sales, Drive Letter: S

Step 8: Click the "Common" tab.

Step 9: Click box that says "Item-level targeting," and then click "Targeting."

Step 10: In the Targeting editor, select "New Item," and then "Security Group." Click the "..." next to group and search for "Sales-Users."
