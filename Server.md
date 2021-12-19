import socket            
 
s = socket.socket()        
print ("Socket successfully created")

port = 12345               
 
s.bind(('', port))        
print ("socket binded to %s" %(port))
 
s.listen(5)    
print ("socket is listening")           

balanceFile = open('Text.txt', 'r')
balance = balanceFile.readline()

while True:
  c, addr = s.accept()    
  print ('Got connection from', addr )
  
  name = c.recv(1024).decode()
  
  if name == 'Pavel':
      c.send(balance.encode())
  if name == 'Ivan':
      c.send(balance.encode(2))
  if name == 'Petya':
      c.send(balance.encode(3))
 
  c.close()
   
  break
