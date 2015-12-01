Create array:
```ruby
p = Array.new(20) # Tablica 20 elementowa
```

Dodanie do tablicy:
```ruby
x=20
p.push(x) # Wstawienie na koniec tablicy ( tablica zmieni rozmiar sama )
# Nie można wstawiać przez wartość p.push(2+3)
```

Generowanie kombinacji:
```ruby
x=5
p.combination(x).to_a # Tworzy nową tablicę zawierającą podzbiory po x elementów
```