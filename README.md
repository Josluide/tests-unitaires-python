# tests-unitaires-python
math_utils.py
def add(a, b):
    """Retourne la somme de deux nombres."""
    return a + b


def subtract(a, b):
    """Retourne la différence entre deux nombres."""
    return a - b


class Calculator:
    """Une classe simple pour effectuer des opérations mathématiques."""
    def multiply(self, a, b):
        return a * b

    def divide(self, a, b):
        if b == 0:
            raise ValueError("Division par zéro interdite")
        return a / b
