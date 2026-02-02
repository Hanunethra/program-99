# program-99
f=open('myfile.','')
f.write('My first file')
f.close()
f=open('myfile.txt','')
f.write('\nWelcome Every')
f.write('\nAppend Mode')
f.close()
f=open('myfile.txt',',')
print(f.read())
f.close()
Output:
My first file
Welcome Every one
Append Mode
