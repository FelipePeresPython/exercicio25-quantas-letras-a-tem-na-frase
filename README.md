```python

print("digite uma frase")
frase=str(input("")).strip().upper()
print(f"tem quantas letras 'a' na frase? {frase.count('A')}")
print(f"onde se encontra a primeira? {frase.find('A')+1}")
print(f"e a ultima? {frase.rfind('A')+1}")
