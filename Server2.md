import socket

s = socket.socket()
print ("Socket successfully created")

port = 12345

s.bind(('', port))
print ("socket binded to %s" %(port))

infoFile = open('info.txt', 'w')
infoFile.writeLines('a')


s.listen(5)
print ("socket is listening")


while True:
    c, addr = s.accept()
    print ('Got connection from', addr )

    name = c.recv(1024).decode()

    if name == 'Pavel':
        balanceFile = open('Text.txt', 'r')
        balance = balanceFile.readline()
        c.send(balance.encode())
    if name == 'Ivan':
        balanceFile = open('Text.txt', 'r')
        balance = balanceFile.readline()
        balance = balanceFile.readline()
        c.send(balance.encode())
    if name == 'Petya':
        balanceFile = open('Text.txt', 'r')
        for i in range(3):
            balance = balanceFile.readline()
        c.send(balance.encode())

    c.close()


