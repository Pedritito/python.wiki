### encoding
# -*- coding: utf8 -*-

### type
list = [
    "toto",
    "titi",
    "tata",
    "tutu",
    "ruru",
    "fufu",
    "tété"
]

dico_en_fr = { "one" : "un", "two" : "deux", "three" : "trois"}



### operators
1 == 1
1 != 2
1 > 2
1 >= 2
1 + 1
1 - 1
1 * 2
1 / 1
14 % 5

### conditions
## if
user_answer = "C"
if user_answer == "B":
    print ("Réponse B")
elif user_answer =="C":
    print ("Réponse C")
else:
    pass
## while
while user_answer != "B":
    user_answer = input("Quelle réponse ?")
## for
for element in list:
    print(element.capitalize())
    
### FUNCTIONS
## definition
def get_first_element_list(my_list):
    var=(my_list[0])
    return (var)
## call
print(get_first_element_list(list))

### USEFULL METHODS - STRINGS
hello = ("lalala gfkfu     fufkg ! kjshcisu ")
## split words / return a list from a string
print(hello.split())
## strip words / beginning to end
print(hello.strip())
## uppercase
print(hello.upper())
## lowercase
print(hello.lower())
## capitalize
print(hello.capitalize())
## format
barbadit = "{character} a dit : {citation}".format(character="Babar", citation="Chalut les zamis !")
print(barbadit)
barbadit = "{} a dit : {}".format("Babar", "Chalut les zamis !")
print(barbadit)

### USEFULLS METHODS -  NUMBERS
(2.5).is_integer()
False

### USEFULLS METHODS - LISTS
list.index("toto") # Valeur => Clé
list.append("ruru") # Ajout en fin de liste
list.insert(3, "lolo") # Suppression élément "toto"
list.pop() # Suppression dernier élément liste
list.remove("lolo") # Suppression élément x dans la liste
lenght = len(list)
print(lenght)
print(list)

characters = ["toto", "titi", "Mowgli","tutu","lulu"]
characters.remove("lulu")
characters.remove("Mowgli")
characters.append("Balou")
print(characters)

### USEFULLS METHOD - DICTIONNARY
dico_en_fr.update({"one" : "Un", "two" : "Deux"})
dico_en_fr.pop("one")

### EXAMPLES
## FUNCTION FORMAT
def create_message(character, quote):
    print(character)
    print(quote)
    return("{} a dit : {}.").format(character.capitalize(), quote)
print(create_message ("toto","Chalut les zamis !"))
## A LIST INTO A DICTIONNARY
program = {"quotes": ["Ecoutez-moi, Monsieur Shakespeare, nous avons beau être ou ne pas être, nous sommes !", "On doit pouvoir choisir entre s'écouter parler et se faire entendre."], "characters": ["alvin et les Chipmunks", "Babar", "betty boop", "balimero", "casper", "le chat potté", "Kirikou"]}
program["characters"]
program["characters"][0]
"alvin et les Chipmunks"
program["characters"] = "Un nouveau nom"

friends = {"nom" : ["Carlito", "Norbert", "Jean"]}
print(friends["nom"][1])

### MODULES
import random
randnumber = random.randint(0,len(list)-1)
print(randnumber)

from turtle import *
color('red', 'yellow')
begin_fill()
while True:
    forward(250)
    left(300)
    if abs(pos()) < 1:
        break
end_fill()
done()

