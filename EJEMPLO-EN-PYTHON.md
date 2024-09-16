# Clase Singleton en Python
class Singleton:
    _instancia = None

    def __new__(cls, *args, **kwargs):
        if not cls._instancia:
            cls._instancia = super(Singleton, cls).__new__(cls, *args, **kwargs)
        return cls._instancia

    def mostrar_mensaje(self):
        print("¡Hola, soy un Singleton!")

# Prueba del Singleton
if __name__ == "__main__":
    singleton1 = Singleton()
    singleton2 = Singleton()

    # Comprobamos que ambas referencias apuntan al mismo objeto
    print(singleton1 is singleton2)  # Debe mostrar "True"

    singleton1.mostrar_mensaje()