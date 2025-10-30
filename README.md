# 🎵 Music Library Database using Amazon DynamoDB

This project demonstrates how to create, modify, query, and delete data in a DynamoDB table using the AWS Management Console.  
It was completed as part of an AWS Skill Builder hands-on lab.

---

## 🧰 AWS Services Used
- **Amazon DynamoDB** – NoSQL database for storing music data
- **AWS Management Console**

---

## 🎯 Objective
To learn the basics of DynamoDB by creating a simple music database table, inserting and modifying items, and practicing query and scan operations.

---

## 🪜 Project Tasks Overview

### **Task 1: Create a New Table**
- Created a table named **Music** in Amazon DynamoDB.
- Defined:
  - **Partition Key:** `Artist` (String)
  - **Sort Key:** `Song` (String)
- Used default settings for capacity and indexing.
- Waited until table status became **Active**.

✅ *Result:* Music table successfully created.

---

### **Task 2: Add Data**
- Added three items to the **Music** table.

| Artist | Song | Album | Year | Extra Attribute |
|--------|------|--------|------|----------------|
| Pink Floyd | Money | The Dark Side of the Moon | 1973 | — |
| John Lennon | Imagine | Imagine | 1971 | Genre: Soft rock |
| Psy | Gangnam Style | Psy 6 (Six Rules), Part 1 | 2011 | LengthSeconds: 219 |

✅ *Result:* Demonstrated DynamoDB’s flexible schema by using different attributes per item.

---

### **Task 3: Modify an Existing Item**
- Selected item where **Artist = Psy**.
- Edited `Year` value from **2011 → 2012**.
- Saved the changes successfully.

✅ *Result:* Learned how to update data in DynamoDB.

---

### **Task 4: Query the Table**
- **Query Operation:**  
  - Partition Key: `Psy`  
  - Sort Key: `Gangnam Style`  
  - Result: Item retrieved instantly.

- **Scan Operation:**  
  - Filter: `Year = 1971`  
  - Result: Displayed John Lennon’s “Imagine”.

✅ *Result:* Practiced using both **Query** (fast) and **Scan** (broad) methods.

---

### **Task 5: Delete the Table**
- Deleted the **Music** table using the console.
- Confirmed deletion by typing `confirm`.

✅ *Result:* Table and all associated items deleted successfully.

---

## 🧠 Key Learnings
- Difference between **Partition Key** and **Sort Key**.
- DynamoDB’s **schema flexibility** (NoSQL concept).
- How to **query and scan** data efficiently.
- Lifecycle of a DynamoDB table from creation to deletion.

---

## 🖼️ Screenshots
You can find step-by-step images in the `/screenshots` folder:
1. Table creation  
2. Item insertion  
3. Query and scan results  
4. Table deletion  

---

## 👨‍💻 Author
**Abhijith Babu**  
AWS & Networking Enthusiast | Cloud Learner | Network Support Engineer  

---

