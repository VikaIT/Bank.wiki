import socket            
 
s = socket.socket()        
print ("Socket successfully created")

port = 12345               
 
s.bind(('', port))        
print ("socket binded to %s" %(port))
 
s.listen(5)    
print ("socket is listening")           

balanceFile = open('Text.txt', 'r')

while True:
  c, addr = s.accept()    
  print ('Got connection from', addr )
  
  name = c.recv(1024).decode()
  
  if name == 'Pavel':
      balance = balanceFile.readline()
      c.send(balance.encode())
  if name == 'Ivan':
      balance = balanceFile.readline(2)
      c.send(balance.encode())
  if name == 'Petya':
      balance = balanceFile.readline(3)
      c.send(balance.encode())
 
  c.close()
   
  break
