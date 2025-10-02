import numpy as np
import csv
file=open("student.csv","w+", newline="")
data=csv.writer(file)
data.writerow(["English","Maths","Science","Social","Hindi"])
l1=[]
l2=[]
l3=[]
l4=[]
l5=[]
for j in range(5):
    s1=int(input("Enter marks of Eng:"))
    l1.append(s1)
for k in range(5):
    s2=int(input("Enter marks of Maths:"))
    l2.append(s2)
for l in range(5):
    s3=int(input("Enter marks of Sci:"))
    l3.append(s3)
for n in range (5):
    s4=int(input("Enter marks of SST:"))
    l4.append(s4)
for m in range(5):
    s5=int(input("Enter marks of Hindi:"))
    l5.append(s5)
Marks=np.array([l1,l2,l3,l4,l5])
mt=Marks.T
data.writerows(mt)
file.close()[np_project_1.ipynb](https://github.com/user-attachments/files/22661087/np_project_1.ipynb)
