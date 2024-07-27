# HERENCIA

## ¿Qué es la herencia?

La herencia es un concepto de la programación orientada a objetos (OOP) que permite a una clase (llamada clase hija o subclase) heredar atributos y métodos de otra clase (llamada clase padre o superclase). Esto promueve la reutilización del código y la creación de una jerarquía de clases.

## Sintaxis de Herencia en Python

En Python, la herencia se implementa especificando la clase padre entre paréntesis al definir la clase hija. Como por ejemplo:

* class Animal:
*     def __init__(self, name):
*         self.name = name

*     def make_sound(self):
*         pass

* class Dog(Animal):
*     def make_sound(self):
*         return "Woof"

* class Cat(Animal):
*     def make_sound(self):
*         return "Meow"

* ### Crear instancias de las subclases

* dog = Dog("Buddy")
* cat = Cat("Whiskers")

* print(dog.name)  # Output: Buddy
* print(dog.make_sound())  # Output: Woof
* print(cat.name)  # Output: Whiskers
* print(cat.make_sound())  # Output: Meow
